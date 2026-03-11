# Dashboard Comments — Architecture Diagram

## 1. System Architecture (Data Flow)

```mermaid
flowchart TB
    subgraph ui [UI Layer]
        ToolbarBtn[Toolbar Toggle Button]
        Sidebar[Comment Sidebar]
        PanelBadge[Panel Comment Badges]
        Composer[Comment Composer]
        Thread[CommentThread]
        Item[CommentItem]
    end

    subgraph fe ["Frontend API Layer"]
        ApiClient[api.ts - RTK Query / getBackendSrv]
    end

    subgraph api [REST API - pkg/api/]
        ListComments["GET /api/dashboards/:uid/comments"]
        CreateComment["POST /api/dashboards/:uid/comments"]
        UpdateComment["PATCH /api/dashboards/:uid/comments/:id"]
        DeleteComment["DELETE /api/dashboards/:uid/comments/:id"]
    end

    subgraph backend [Backend Services - pkg/services/]
        Handlers[dashboard_comments.go]
        CommentService[CommentService]
        CommentStore[commentStore - xorm]
        FeatureToggle[enableDashboardComments]
    end

    subgraph db [Database]
        DashCommentTable[(dashboard_comment)]
    end

    ToolbarBtn --> Sidebar
    PanelBadge --> Sidebar
    Sidebar --> Thread
    Thread --> Item
    Sidebar --> Composer
    Sidebar --> ApiClient
    Composer --> ApiClient

    ApiClient --> ListComments
    ApiClient --> CreateComment
    ApiClient --> UpdateComment
    ApiClient --> DeleteComment

    ListComments --> Handlers
    CreateComment --> Handlers
    UpdateComment --> Handlers
    DeleteComment --> Handlers

    Handlers --> FeatureToggle
    Handlers --> CommentService
    CommentService --> CommentStore
    CommentStore --> DashCommentTable
```

---

## 2. Layer Architecture (Stack View)

```mermaid
flowchart LR
    subgraph presentation [Presentation]
        direction TB
        Toolbar[Toolbar Button]
        Drawer[Drawer/Sidebar]
        Thread[CommentThread]
        Item[CommentItem]
        Composer[CommentComposer]
    end

    subgraph data [Data Fetching]
        Api[api.ts]
    end

    subgraph transport [Transport]
        REST[REST API]
    end

    subgraph domain [Domain]
        Service[CommentService]
    end

    subgraph persistence [Persistence]
        Store[sqlStore]
        DB[(SQLite/Postgres)]
    end

    presentation --> data
    data --> transport
    transport --> domain
    domain --> persistence
```

---

## 3. File & Package Structure

```mermaid
flowchart TD
    subgraph frontend [public/app/features/dashboard-scene/]
        comments_dir[comments/]
        api_ts[api.ts]
        CommentSidebar[CommentSidebar.tsx]
        CommentThread[CommentThread.tsx]
        CommentItem[CommentItem.tsx]
        CommentComposer[CommentComposer.tsx]
        registerAction[registerDynamicDashNavAction]
        PanelNotices[PanelNotices.tsx]
    end

    subgraph backend_pkg [pkg/]
        api_dir[api/]
        dashboard_comments_go[dashboard_comments.go]
        dtos_dir[api/dtos/]
        dc_dtos[dashboard_comments.go]
        services_dir[services/]
        dashboardcomments_dir[dashboardcomments/]
        models[models.go]
        store[store.go]
        service[service.go]
        sqlstore_migrations[sqlstore/migrations/]
        dashboard_comment_mig[dashboard_comment_mig.go]
    end

    subgraph featuremgmt [Feature Toggles]
        registry[registry.go]
        toggles_gen[toggles_gen.go]
    end

    comments_dir --> api_ts
    comments_dir --> CommentSidebar
    comments_dir --> CommentThread
    comments_dir --> CommentItem
    comments_dir --> CommentComposer
    registerAction --> CommentSidebar
    PanelNotices --> comments_dir

    api_dir --> dashboard_comments_go
    dashboard_comments_go --> dtos_dir
    dtos_dir --> dc_dtos

    services_dir --> dashboardcomments_dir
    dashboardcomments_dir --> models
    dashboardcomments_dir --> store
    dashboardcomments_dir --> service

    sqlstore_migrations --> dashboard_comment_mig

    registry --> toggles_gen
```

---

## 4. Dependency DAG — Phase Ordering for Parallel Work

Shows which phases block each other. **Phases on the same row can run in parallel** once their dependencies are done.

```mermaid
flowchart TD
    P1[Phase 1: Feature Toggle]
    P2a[Phase 2a: Migration]
    P2b[Phase 2b: CommentService]
    P2c[Phase 2c: Wire DI]
    P3[Phase 3: REST API]
    P4a[Phase 4a: FE API Client]
    P4b[Phase 4b: Sidebar Components]
    P4c[Phase 4c: Toolbar Button]
    P4d[Phase 4d: Panel Badges]
    P5[Phase 5: Documentation]

    P1 --> P2a
    P1 --> P2b
    P2a --> P2b
    P2b --> P2c
    P2c --> P3

    P3 --> P4a
    P3 --> P4b

    P4a --> P4b
    P4a --> P4c
    P4a --> P4d

    P4b --> P4c
    P4b --> P4d

    P4c --> P5
    P4d --> P5
```

### Parallel Work Distribution

| Wave | Phases (parallel within wave) | Who Can Work |
|------|-------------------------------|--------------|
| **1** | Phase 1 only | Dev A |
| **2** | Phase 2a, Phase 2b (after 1) | Dev A (migration), Dev B (service models/store) |
| **3** | Phase 2c (after 2a + 2b) | Dev A or B |
| **4** | Phase 3 (after 2c) | Dev A or B |
| **5** | Phase 4a, Phase 4b (after 3) | Dev A (API client), Dev B (components) |
| **6** | Phase 4c, Phase 4d (after 4a + 4b) | Dev A (toolbar), Dev B (badges) |
| **7** | Phase 5 (after 4c + 4d) | Any |

### Critical Path

```
P1 → P2a → P2b → P2c → P3 → P4a → P4b → P4c → P5
```

### Fastest Parallel Schedule (2 devs)

- **Dev A:** 1 → 2a → 2c → 3 → 4a → 4c → 5
- **Dev B:** (wait for 1) → 2b → (wait for 2c) → 4b → 4d → (handoff to A or both for 5)

---

## 5. Data Model

```mermaid
erDiagram
    dashboard_comment {
        bigint id PK
        bigint org_id
        varchar dashboard_uid
        bigint panel_id "nullable"
        bigint parent_id "nullable"
        bigint user_id
        text content
        datetime created
        datetime updated
    }

    dashboard_comment ||--o{ dashboard_comment : "parent_id → replies"
```

---

## 6. Request/Response Flow (Create Comment)

```mermaid
sequenceDiagram
    participant User
    participant Composer
    participant Api
    participant Handler
    participant Service
    participant Store
    participant DB

    User->>Composer: Submit comment
    Composer->>Api: POST /dashboards/:uid/comments
    Api->>Handler: CreateDashboardComment
    Handler->>Handler: Check feature toggle
    Handler->>Handler: Check dashboards:write
    Handler->>Service: Create(ctx, cmd)
    Service->>Service: Validate content (2000 chars)
    Service->>Store: Insert(comment)
    Store->>DB: INSERT INTO dashboard_comment
    DB-->>Store: id
    Store-->>Service: comment
    Service-->>Handler: CommentDTO
    Handler-->>Api: 201 JSON
    Api-->>Composer: Response
    Composer->>Composer: Refetch list
```
