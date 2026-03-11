---
name: Dashboard Comments Feature
overview: "Implement threaded commenting on Grafana dashboards across 5 phases: feature toggle, database/service layer, REST API, frontend UI (sidebar + panel badges), and documentation. The feature is gated behind an experimental toggle `enableDashboardComments`."
todos:
  - id: phase-1-toggle
    content: "Phase 1: Register `enableDashboardComments` feature toggle in registry.go and run `make gen-feature-toggles`"
    status: pending
  - id: phase-2a-migration
    content: "Phase 2a: Create `dashboard_comment` table migration in `pkg/services/sqlstore/migrations/dashboard_comment_mig.go` and wire into migration runner"
    status: pending
  - id: phase-2b-service
    content: "Phase 2b: Implement `CommentService` in `pkg/services/dashboardcomments/` with models, store, service, and unit tests"
    status: pending
  - id: phase-2c-wire
    content: "Phase 2c: Register CommentService in Wire DI and run `make gen-go`"
    status: pending
  - id: phase-3-api
    content: "Phase 3: Implement REST API endpoints in `pkg/api/dashboard_comments.go`, register routes in `api.go`, add DTOs and integration tests"
    status: pending
  - id: phase-4a-fe-api
    content: "Phase 4a: Build frontend API client for comment endpoints"
    status: pending
  - id: phase-4b-sidebar
    content: "Phase 4b: Build CommentSidebar, CommentThread, CommentItem, CommentComposer components"
    status: pending
  - id: phase-4c-toolbar
    content: "Phase 4c: Add toolbar toggle button via registerDynamicDashNavAction, gated by feature toggle"
    status: pending
  - id: phase-4d-badges
    content: "Phase 4d: Add panel comment count badges in VizPanelHeaderActions or PanelNotices"
    status: pending
  - id: phase-5-docs
    content: "Phase 5: Add documentation page and define toggle promotion criteria"
    status: pending
isProject: false
---

# Dashboard Comments Implementation Plan

## PRD Reference

[Linear: TAM-49 — Dashboard Comments](https://linear.app/anysphere/issue/TAM-49/dashboard-comments)

Branch: `noahzender/tam-49-dashboard-comments`

## Architecture Overview

```mermaid
flowchart TD
    subgraph frontend [Frontend - React]
        ToolbarBtn[Toolbar Toggle Button]
        Sidebar[Comment Sidebar]
        PanelBadge[Panel Comment Badges]
        Composer[Comment Composer]
    end

    subgraph api [REST API]
        ListComments["GET /api/dashboards/:uid/comments"]
        CreateComment["POST /api/dashboards/:uid/comments"]
        UpdateComment["PATCH /api/dashboards/:uid/comments/:id"]
        DeleteComment["DELETE /api/dashboards/:uid/comments/:id"]
    end

    subgraph backend [Backend Services]
        CommentService[CommentService]
        CommentStore[commentStore - xorm]
        FeatureToggle[enableDashboardComments toggle]
    end

    subgraph db [Database]
        DashCommentTable[dashboard_comment table]
    end

    ToolbarBtn --> Sidebar
    PanelBadge --> Sidebar
    Sidebar --> Composer
    Sidebar --> ListComments
    Composer --> CreateComment
    Sidebar --> UpdateComment
    Sidebar --> DeleteComment

    ListComments --> CommentService
    CreateComment --> CommentService
    UpdateComment --> CommentService
    DeleteComment --> CommentService

    CommentService --> FeatureToggle
    CommentService --> CommentStore
    CommentStore --> DashCommentTable
```



---

## Phase 1: Feature Toggle Registration

**Goal:** Register `enableDashboardComments` as an experimental toggle, unblocking all other phases.

**Files to modify:**

- `[pkg/services/featuremgmt/registry.go](pkg/services/featuremgmt/registry.go)` — Add a new `FeatureFlag` entry

**Pattern to follow** (from existing experimental toggles like `lokiExperimentalStreaming`):

```go
{
    Name:        "enableDashboardComments",
    Description: "Enable threaded commenting on dashboards and panels",
    Stage:       FeatureStageExperimental,
    Owner:       grafanaDashboardsSquad, // or appropriate owner constant
    Expression:  "false",
},
```

**Then run:** `make gen-feature-toggles` to auto-generate:

- `pkg/services/featuremgmt/toggles_gen.go` — Go constant `FlagEnableDashboardComments`
- `packages/grafana-data/src/types/featureToggles.gen.ts` — TS type `enableDashboardComments?: boolean`
- `toggles_gen.csv`, `toggles_gen.json`, docs page

---

## Phase 2: Database Migration and Comment Service

**Goal:** Create the storage layer and core Go service for comment CRUD.

### 2a. Database Migration

**New file:** `pkg/services/sqlstore/migrations/dashboard_comment_mig.go`

Follow the annotation migration pattern from `[pkg/services/sqlstore/migrations/annotation_mig.go](pkg/services/sqlstore/migrations/annotation_mig.go)`:

```go
func addDashboardCommentMig(mg *Migrator) {
    table := Table{
        Name: "dashboard_comment",
        Columns: []*Column{
            {Name: "id", Type: DB_BigInt, IsPrimaryKey: true, IsAutoIncrement: true},
            {Name: "org_id", Type: DB_BigInt, Nullable: false},
            {Name: "dashboard_uid", Type: DB_NVarchar, Length: 40, Nullable: false},
            {Name: "panel_id", Type: DB_BigInt, Nullable: true},
            {Name: "parent_id", Type: DB_BigInt, Nullable: true},
            {Name: "user_id", Type: DB_BigInt, Nullable: false},
            {Name: "content", Type: DB_Text, Nullable: false},
            {Name: "created", Type: DB_DateTime, Nullable: false},
            {Name: "updated", Type: DB_DateTime, Nullable: false},
        },
        Indices: []*Index{
            {Cols: []string{"org_id", "dashboard_uid"}, Type: IndexType},
            {Cols: []string{"org_id", "dashboard_uid", "panel_id"}, Type: IndexType},
            {Cols: []string{"parent_id"}, Type: IndexType},
        },
    }
    mg.AddMigration("create dashboard_comment table v1", NewAddTableMigration(table))
    // Add index migrations...
}
```

**Wire into runner:** Add `addDashboardCommentMig(mg)` in `[pkg/services/sqlstore/migrations/migrations.go](pkg/services/sqlstore/migrations/migrations.go)` `AddMigration()`.

### 2b. Comment Service

**New directory:** `pkg/services/dashboardcomments/`

- `models.go` — `Comment` (DB model), `CommentDTO` (API model), `CreateCommentCmd`, `UpdateCommentCmd`, `ListCommentsQuery`
- `store.go` — `Store` interface + `sqlStore` implementation using xorm
- `service.go` — `Service` struct with feature toggle check, CRUD methods, author-only edit/delete enforcement, admin override for delete
- `service_test.go` — Unit tests covering CRUD, threading, toggle-off returns error, author-only enforcement

**Key design decisions:**

- Content capped at 2000 characters (validate in service layer)
- Threading is one level deep: `parent_id` references a top-level comment; replies to replies are flattened
- `List` returns comments ordered by `created ASC`, grouped by thread (top-level + replies)
- Service checks `features.IsEnabled(ctx, featuremgmt.FlagEnableDashboardComments)` at each method entry
- Wire DI: register service in `pkg/server/wire.go`, run `make gen-go`

---

## Phase 3: REST API Endpoints

**Goal:** Expose comment CRUD via HTTP, gated behind the feature toggle.

**Files to modify:**

- `[pkg/api/api.go](pkg/api/api.go)` — Register routes under the dashboard group (near line 505)
- **New file:** `pkg/api/dashboard_comments.go` — Handler implementations
- **New file:** `pkg/api/dtos/dashboard_comments.go` — Request/response DTOs

### Route Registration

Add to `pkg/api/api.go` after the existing dashboard routes:

```go
// Dashboard comments (gated by enableDashboardComments toggle)
dashCommentsRoute := apiRoute.Group("/dashboards/uid/:uid/comments", authorize(
    ac.EvalPermission(dashboards.ActionDashboardsRead, dashUIDScope),
))
dashCommentsRoute.Get("/", routing.Wrap(hs.ListDashboardComments))
dashCommentsRoute.Post("/", authorize(
    ac.EvalPermission(dashboards.ActionDashboardsWrite, dashUIDScope),
), routing.Wrap(hs.CreateDashboardComment))
dashCommentsRoute.Patch("/:commentId", authorize(
    ac.EvalPermission(dashboards.ActionDashboardsWrite, dashUIDScope),
), routing.Wrap(hs.UpdateDashboardComment))
dashCommentsRoute.Delete("/:commentId", authorize(
    ac.EvalPermission(dashboards.ActionDashboardsWrite, dashUIDScope),
), routing.Wrap(hs.DeleteDashboardComment))
```

### Permission Model (no new RBAC actions per PRD)

- **GET** (list) — `dashboards:read` on the dashboard (route-level)
- **POST** (create), **PATCH** (update), **DELETE** (delete) — `dashboards:write` on the dashboard (route-level)
- **PATCH/DELETE** — handler-level check: author-only for edit/delete, org admin override for delete
- Toggle check: all handlers return 404 when `enableDashboardComments` is off

### DTOs

```go
// pkg/api/dtos/dashboard_comments.go
type CreateDashboardCommentCmd struct {
    Content  string `json:"content" binding:"Required"`
    PanelID  *int64 `json:"panelId,omitempty"`
    ParentID *int64 `json:"parentId,omitempty"`
}

type UpdateDashboardCommentCmd struct {
    Content string `json:"content" binding:"Required"`
}

type DashboardCommentDTO struct {
    ID           int64     `json:"id"`
    DashboardUID string    `json:"dashboardUid"`
    PanelID      *int64    `json:"panelId,omitempty"`
    ParentID     *int64    `json:"parentId,omitempty"`
    UserID       int64     `json:"userId"`
    UserLogin    string    `json:"userLogin"`
    UserAvatarURL string   `json:"userAvatarUrl,omitempty"`
    Content      string    `json:"content"`
    Created      time.Time `json:"created"`
    Updated      time.Time `json:"updated"`
}
```

### Handler Pattern

Follow the annotation handler pattern from `[pkg/api/annotations.go](pkg/api/annotations.go)`:

1. Check feature toggle — return 404 if off
2. Extract `:uid` from path, resolve dashboard exists
3. Bind request DTO
4. Delegate to `CommentService`
5. Return JSON response with standard error format

### Tests

- **New file:** `pkg/api/dashboard_comments_test.go` — Integration tests covering:
  - Viewer can list comments, cannot create
  - Editor can create, edit own, delete own
  - Admin can delete any comment
  - 404 when toggle is off
  - 404 for nonexistent dashboard

---

## Phase 4: Frontend — Comment Sidebar and Panel Indicators

**Goal:** Build the React UI for viewing, creating, and managing comments.

### 4a. API Client

**New file:** `public/app/features/dashboard-scene/comments/api.ts`

RTK Query or `getBackendSrv()` client for the four endpoints. Follows existing patterns in `public/app/features/`.

### 4b. Comment Sidebar Component

**New directory:** `public/app/features/dashboard-scene/comments/`

Components:

- `CommentSidebar.tsx` — Main container, uses `Drawer` from `@grafana/ui` (following the pattern in `[public/app/features/dashboard/components/Inspector/InspectContent.tsx](public/app/features/dashboard/components/Inspector/InspectContent.tsx)`)
- `CommentThread.tsx` — Renders a top-level comment with nested replies
- `CommentItem.tsx` — Single comment: avatar, author, relative time, content (rendered via `react-markdown`), edit/delete actions
- `CommentComposer.tsx` — Textarea with markdown preview, submit/cancel buttons; used for new comments, replies, and edits

### 4c. Toolbar Button

**Where to add:**

- Dashboard-scene (primary): Use `registerDynamicDashNavAction` from `[public/app/features/dashboard-scene/utils/registerDynamicDashNavAction.ts](public/app/features/dashboard-scene/utils/registerDynamicDashNavAction.ts)` to add a "Comments" `ToolbarButton` on the right side
- Gate behind `config.featureToggles.enableDashboardComments`
- Toggle opens/closes the `CommentSidebar` as a `Drawer`

### 4d. Panel Comment Badges

**Where to add:**

- Dashboard-scene: Extend `[public/app/features/dashboard-scene/scene/PanelNotices.tsx](public/app/features/dashboard-scene/scene/PanelNotices.tsx)` or `[VizPanelHeaderActions.tsx](public/app/features/dashboard-scene/scene/VizPanelHeaderActions.tsx)` to show a comment count badge
- Clicking the badge opens the sidebar filtered to `?panelId=<id>`

### 4e. State Management

Use React context or a lightweight Zustand store scoped to the dashboard:

- `isOpen: boolean` — sidebar visibility
- `filterPanelId: number | null` — when filtering by panel
- `comments: CommentDTO[]` — fetched from API
- Refetch on create/update/delete

### Key Frontend Files Summary


| Component      | Location                                                                                    |
| -------------- | ------------------------------------------------------------------------------------------- |
| API client     | `public/app/features/dashboard-scene/comments/api.ts`                                       |
| Sidebar        | `public/app/features/dashboard-scene/comments/CommentSidebar.tsx`                           |
| Thread         | `public/app/features/dashboard-scene/comments/CommentThread.tsx`                            |
| Item           | `public/app/features/dashboard-scene/comments/CommentItem.tsx`                              |
| Composer       | `public/app/features/dashboard-scene/comments/CommentComposer.tsx`                          |
| Toolbar button | Registered via `registerDynamicDashNavAction`                                               |
| Panel badge    | `public/app/features/dashboard-scene/scene/PanelNotices.tsx` or `VizPanelHeaderActions.tsx` |


---

## Phase 5: Documentation and Toggle Promotion

**Goal:** Document the feature and define promotion criteria.

- Add docs page at `docs/sources/dashboards/dashboard-comments/index.md`
- Cover: enabling the toggle, using comments, permission behavior
- Define promotion criteria: p95 latency < 200ms for list endpoint (500 comments), adoption metrics, UX feedback

---

## Cross-Cutting Concerns

- **Pagination:** List endpoint supports `?limit=` and `?offset=` query params from day one
- **Multi-org isolation:** All queries include `org_id` filter; enforced in store layer
- **Content validation:** 2000 character max, basic markdown only (no HTML)
- **XSS prevention:** Use `react-markdown` for rendering (per workspace rules); never use `dangerouslySetInnerHTML`
- **Wire DI:** After adding `CommentService`, run `make gen-go` to regenerate Wire bindings

