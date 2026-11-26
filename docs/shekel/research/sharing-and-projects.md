# Workflow sharing, projects and license gates in n8n Community

Source: `n8n@2.49.7` worktree (`git describe`: `n8n@2.49.7-1-gd2fa28342f`). Researched 2026-11-26.
Licensing note: files with `.ee.` in the name or in a `.ee` directory are under the n8n
Enterprise License. For those files, this note gives only the path and the gate. It does not
describe their logic. Code outside `.ee` is quoted briefly.

## Summary

1. **The license gates writes, not reads.** Creating shares (`PUT /rest/workflows/:id/share`,
   `@Licensed('feat:sharing')`), creating team projects (`@Licensed('feat:projectRole:admin')` plus
   the `quota:maxTeamProjects` quota), assigning licensed project roles, and changing global roles to
   `admin` (`feat:advancedPermissions`) are all license-gated. The **read-time authorization**
   (`@ProjectScope` middleware → `userHasScopes`, `WorkflowFinderService`,
   `SharedWorkflowRepository.buildSharedWorkflowIdsSubquery`, `RoleService.rolesWithScope`) has
   **no license check**. It uses only the `shared_workflow`, `project_relation` and `role`/`role_scope` rows.
2. **Existing rows are honoured.** Suppose a `shared_workflow` row (`role = 'workflow:editor'`) points
   another member's workflow at member B's personal project. With no license, B can do these things
   through the normal REST endpoints: list it (`GET /rest/workflows` with no project filter, and
   `?onlySharedWithMe=true`), open it (`GET /rest/workflows/:id`), save it (`PATCH`), run it
   (`POST /:id/run`), publish or activate it, and see its executions (REST). Credentials owned by the
   workflow's home project work at execution time because the credential check is project-based.
3. **Without `feat:sharing`, core code changes behaviour in five places:** the `GET /:id` response
   has no `usedCredentials`; `PATCH` always force-saves (no checksum conflict detection); the
   credential tamper guard on save is skipped; the public API executions endpoints fall back to
   "owner-only"; and the frontend hides or upsells the share UI and turns off some credential
   filters. None of these blocks the access described in point 2. Uncertainty is flagged below.
4. **A free, supported way to co-edit does not exist for two members.** The `owner` global role can
   read and edit every workflow (global `workflow:read`/`workflow:update` scopes). `global:admin`
   gets the same scopes but needs `feat:advancedPermissions` to assign. There is only one owner. Docs:
   on Community, "Only the instance owner and the user who creates them can access workflows and
   credentials" (https://docs.n8n.io/hosting/community-edition-features/).

## 1. Data model (`packages/@n8n/db`)

| Table / entity | File | Key columns |
|---|---|---|
| `project` | `packages/@n8n/db/src/entities/project.ts:69-110` | `type: 'personal' \| 'team'` (`:74-75`), `creatorId` (`:104-105`), relations to `projectRelations`, `sharedWorkflows`, `sharedCredentials` |
| `project_relation` | `packages/@n8n/db/src/entities/project-relation.ts:8-24` | PK (`userId`, `projectId`); `role` is FK to `role.slug` (`:10-12`) |
| `shared_workflow` | `packages/@n8n/db/src/entities/shared-workflow.ts:8-24` | PK (`workflowId`, `projectId`); `role: WorkflowSharingRole` varchar (`:10-11`) |
| `shared_credentials` | `packages/@n8n/db/src/entities/shared-credentials.ts:8-24` | PK (`credentialsId`, `projectId`); `role: CredentialSharingRole` |
| `role` | `packages/@n8n/db/src/entities/role.ts:8-66` | `slug` PK, `systemRole`, `roleType: 'global'\|'project'\|'workflow'\|'credential'\|'secretsProviderConnection'` (`:49`), many-to-many `scopes` through the `role_scope` join table (`:57-65`) |
| `scope` | `packages/@n8n/db/src/entities/scope.ts:3-27` | `slug` PK |
| `user.role` | `packages/@n8n/db/src/entities/user.ts:57-59` | FK `roleSlug` → `role.slug` (global role) |

The model is indirect. A workflow is never shared with a *user*. It is shared with a *project*
(`shared_workflow`). A user reaches it through a `project_relation` on that project. Every user has
one **personal project**, where they hold `project:personalOwner`. A share "to user B" is therefore a
`shared_workflow(workflowId, projectId = B's personal project, role = 'workflow:editor')` row. You
can see this in the share endpoint: `packages/cli/src/workflows/workflows.controller.ts:591-593`
filters `sw.role === 'workflow:editor'` and treats `shareWithIds` as project IDs. It also notifies the
`PROJECT_OWNER_ROLE_SLUG` relation holders of those projects (`:641-648`).

Role names and descriptions: `packages/@n8n/permissions/src/roles/all-roles.ts:18-57` (non-ee).
- Global roles: `global:owner`, `global:admin`, `global:member`, `global:chatUser`, `global:agent`.
- Project roles: `project:personalOwner`, `project:admin`, `project:editor`, `project:viewer`,
  `project:chatUser` (slug constants in `packages/@n8n/permissions/src/constants.ee.ts`).
- Workflow sharing roles: `workflow:owner`, `workflow:editor`.
- Credential sharing roles: `credential:owner`, `credential:user`.

The role → scope mappings are only in Enterprise-licensed files. They are cited here, not reproduced:
- `packages/@n8n/permissions/src/roles/role-maps.ee.ts` (aggregates the maps)
- `packages/@n8n/permissions/src/roles/scopes/global-scopes.ee.ts` (`GLOBAL_OWNER_SCOPES` `:3`,
  `GLOBAL_ADMIN_SCOPES` `:225`, `GLOBAL_MEMBER_SCOPES` `:227`)
- `.../scopes/project-scopes.ee.ts`, `.../workflow-sharing-scopes.ee.ts`, `.../credential-sharing-scopes.ee.ts`

At runtime the same mapping is in the DB (`role`, `role_scope`, `scope`). If you need the exact
lists without reading `.ee` code, query `role_scope` on a running instance. The user-visible summary
comes from the docs:
- A workflow editor "Can view … update … run … export" and "Can't share or delete the workflow".
  "Workflow sharing allows editors to use all credentials used in the workflow"
  (https://docs.n8n.io/workflows/sharing/).
- "Owner and Admin … View and share all workflows … View, edit, and share all credentials"; Member has
  neither (https://docs.n8n.io/user-management/account-types/).

Facts checked against the `.ee` scope file (presence only, no logic): the owner global list includes
`workflow:read`/`workflow:update`/`workflow:list` (`global-scopes.ee.ts:132,135,139`). Admin is a copy
of owner (`:225`). The member global list includes `user:list` and **no** `workflow:*`
or `project:create` scopes. Members therefore get workflow access only through project relations and shares.

## 2. How a workflow request is authorized

**Decorators** (non-ee): `packages/@n8n/decorators/src/controller/scoped.ts:7-15,33,52`.
`@GlobalScope(s)` checks only the global role. `@ProjectScope(s)` checks the project or resource
first, then the global role. Both set `routeMetadata.accessScope`. `@Licensed(feature)`
(`packages/@n8n/decorators/src/controller/licensed.ts:7-15`) sets `routeMetadata.licenseFeature`.

**Middleware** (non-ee): `packages/cli/src/controller.registry.ts`
- `:243-245` pushes the license middleware when `route.licenseFeature` is set. It returns HTTP 403
  `"Plan lacks license for this feature"` (`:260-268`).
- `:247-249` and `:270-295` push the scope middleware, which calls
  `userHasScopes(req.user, [scope], globalOnly, req.params)`. The result is 403 (`MISSING_SCOPE`) or
  404 when the resource is not found.

**`userHasScopes`** is defined in `packages/cli/src/permissions.ee/check-access.ts:54` (an
Enterprise-licensed directory, so its logic is not described here). Its imports (`:1-18`) include no
`License`/`LicenseState`, and a grep for `icense` in the file finds nothing. **It is not license-gated.**
Note: the core authorization function is in a `.ee` directory. **Do not change this file.**

**WorkflowFinderService** (non-ee): `packages/cli/src/workflows/workflow-finder.service.ts`
- `findWorkflowForUser` (`:51-78`) builds a `where` with `buildSingleWorkflowReadWhere` (`:108-134`).
  If the user has the scopes globally, the filter is empty (`:113`). If not, the query requires
  `shared_workflow.role IN (workflow roles that have the scopes)` **and**
  `project.projectRelations.userId = user.id AND role IN (project roles that have the scopes)`
  (`:125-133`).
- `findAllWhere` (`:136-185`) uses the same pattern for lists.
- `RoleService.rolesWithScope` (`packages/@n8n/backend-services/src/services/role.service.ts:456-472`)
  reads from the role cache. **It has no license filter.**
- `RoleService.isRoleLicensed` (`:474-496`) maps `project:admin` → `feat:projectRole:admin`,
  `project:editor` → `feat:projectRole:editor`, `project:viewer` → `feat:projectRole:viewer`,
  `global:admin` → `feat:advancedPermissions`, and custom roles → custom roles license. It is called
  only on **write/assign** paths (see §3), never by the read queries.

**Resource scopes returned to the UI**: `WorkflowService.getWorkflowScopes`
(`packages/cli/src/workflows/workflow.service.ts:2077-2086`) calls
`ProjectService.getProjectRelationsForUser` (`packages/cli/src/services/project.service.ee.ts:563`, ee)
and the `shared_workflow` rows, and then `roleService.combineResourceScopes`. It has no license check.

**Global `owner` vs `member`:** `hasGlobalScope(user, 'workflow:read')` short-circuits the filters in
the following places:
- `workflow-finder.service.ts:113,158`
- `shared-workflow.repository.ts:471` (`packages/@n8n/db/src/repositories/shared-workflow.repository.ts`)
- `workflow.service.ts:330`

The owner (and a licensed admin) therefore sees and edits **all** workflows, including members'
personal ones. A member sees only rows reached through `project_relation`.

## 3. License gates (complete list for sharing, projects and roles)

Gate helpers:
- `packages/cli/src/license.ts`: `isSharingEnabled` `:336`, `isAdvancedPermissionsLicensed` `:376`,
  `isProjectRole{Admin,Editor,Viewer}Licensed` `:421-433`, `isFoldersEnabled` `:441`,
  `getTeamProjectLimit` `:523-524` (`?? 0`).
- `packages/@n8n/backend-common/src/license-state.ts`: `isSharingLicensed` `:77-78`,
  `isAdvancedPermissionsLicensed` `:133`, `isProjectRole*Licensed` `:185-194`, `isFoldersLicensed`
  `:201`, `getMaxTeamProjects` `:269-270` (`?? 0`).

With no license file, the quota resolves to `0`, so team projects are off.

### Backend gates

| Gate | Where | Ee? | What it gates |
|---|---|---|---|
| `@Licensed('feat:sharing')` | `packages/cli/src/workflows/workflows.controller.ts:570-571` | core | `PUT /rest/workflows/:id/share`, the only REST way to create or remove `workflow:editor` shares |
| `@Licensed('feat:sharing')` | `packages/cli/src/credentials/credentials.controller.ts:569-570` | core | `PUT /rest/credentials/:id/share` |
| `isSharingLicensed()` | `credentials.controller.ts:408` and `public-api/v1/controllers/credentials.public.controller.ts:301` | core | changing a credential's `isGlobal` |
| `isSharingEnabled()` branch | `workflows.controller.ts:214-285` | core | `GET /rest/workflows/:id`. **Both** branches call `findWorkflowForUser(..., ['workflow:read'])` and `addOwnerAndSharings`. Only the licensed branch also calls `addCredentialsToWorkflow` (`:247`), which fills `usedCredentials`. The unlicensed branch returns the same workflow without that field. |
| `isSharingEnabled()` | `workflows.controller.ts:334-338` | core | `PATCH /rest/workflows/:id`: when unlicensed, `forceSave` is forced to `true`, so checksum conflict detection is off |
| `isSharingLicensed()` | `packages/cli/src/workflows/workflow.service.ts:668-697` | core | on update, runs `EnterpriseWorkflowService.preventTampering` (ee) only when licensed. Unlicensed saves skip the credential tamper guard. |
| `isSharingLicensed()` | `packages/cli/src/workflows/workflow-creation.service.ts:246` | core | on create, checks that the user can access referenced credentials only when licensed |
| `isSharingEnabled()` | `packages/cli/src/executions/executions.controller.ts:81-83` | core | chooses the ee or core `findOne` for one execution. The access list itself (`getAccessibleWorkflowIds`, `:30-32`) is scope-based. |
| `isSharingLicensed()` | `packages/@n8n/backend-services/src/services/workflow-sharing.service.ts:110-124` (`getSharedWorkflowIdsForScopes`) | core | **The one read-time license filter.** Unlicensed, it returns only `workflow:owner` rows in projects where the user is `project:personalOwner`. It is used **only** by public API executions (`packages/cli/src/public-api/v1/controllers/executions.public.controller.ts:117,183,239,266,293,324,366,406`). |
| `@Licensed('feat:projectRole:admin')` | `packages/cli/src/controllers/project.controller.ts:101-105` | core | `POST /rest/projects` (create team project) |
| `quota:maxTeamProjects` | `packages/cli/src/services/project.service.ee.ts:487-492` (`createTeamProject`) | ee | team project count limit (`TeamProjectOverQuotaError`, caught at `project.controller.ts:115`) |
| `isRoleLicensed` (`UnlicensedProjectRoleError`) | `project.service.ee.ts:775-785` (`checkRolesLicensed`, called from `syncProjectRelations` `:575`, `addUsersToProject` `:666`, `addUsersWithConflictSemantics` `:719`) and `:875-879` (`changeUserRoleInProject`) | ee | assigning `project:admin/editor/viewer` or custom roles to project members. **Write-time only.** |
| `@Licensed('feat:advancedPermissions')` | `packages/cli/src/controllers/users.controller.ts:200-203` | core | `PATCH /rest/users/:id/role` (change global role) |
| `isAdvancedPermissionsLicensed()` | `packages/cli/src/services/user.service.ts:614` | core | inviting a user as `global:admin` |
| `isRoleLicensed` for custom roles | `user.service.ts:398-408` | core | the comment says built-in roles are not gated here; the REST endpoint gates admin |
| `@Licensed('feat:folders')` | `packages/cli/src/controllers/folder.controller.ts:76,94,111,132,149,166,181,200,222` | core | folder CRUD (free with registered Community, see docs) |
| Custom roles | `RoleService.isRoleLicensed` → `isCustomRolesLicensed` (`role.service.ts:477-480`) | core | assigning non-built-in roles |
| Frontend settings | `packages/cli/src/services/frontend.service.ts:559` (`sharing`), `:584` (`advancedPermissions`), `:588` (`customRoles`), `:683` (`projects.team.limit`), `:686` (`folders.enabled`) | core | feeds `useSettingsStore().isEnterpriseFeatureEnabled` |

Not license-gated (confirmed by reading):
- `PUT /rest/workflows/:id/transfer` and `GET /:id/transfer-preview` (`workflows.controller.ts:653-683`)
  need only `@ProjectScope('workflow:move')`. They delegate to `EnterpriseWorkflowService.transferWorkflow`
  (`packages/cli/src/workflows/workflow.service.ee.ts:804`). That file contains no license reference.
  The destination is resolved with `getProjectWithScope(..., ['workflow:create'])` (`:1038-1047`).
- `WorkflowFinderService`, `SharedWorkflowRepository.buildSharedWorkflowIdsSubquery`, `RoleService.rolesWithScope`,
  `CredentialsPermissionChecker`, `SubworkflowPolicyChecker`, and `CollaborationService` (no `icense` match
  in `packages/cli/src/collaboration/*.ts`).
- `workflow-execution.service.ts`, `ownership.service.ts`, `active-workflow-manager.ts` (no `icense` match).

### Read-time trace when sharing is NOT licensed and a `workflow:editor` row exists for member B

Setup: workflow W, `shared_workflow(W, A_personal, 'workflow:owner')` and
`shared_workflow(W, B_personal, 'workflow:editor')`. B has `project_relation(B, B_personal, 'project:personalOwner')`.

| Operation | Path | Result for B | Evidence |
|---|---|---|---|
| List (overview, no `projectId`) | `GET /rest/workflows` → `WorkflowService.getMany` → standard branch (`workflow.service.ts:337-344`) → `buildSharedWorkflowIdsSubquery` (`shared-workflow.repository.ts:471-486`) | **Visible**, provided `workflow:editor` and `project:personalOwner` both carry `workflow:read`. Per the docs they do. | no license check in either function |
| List "Shared with me" | `?onlySharedWithMe=true` → `shared-workflow.repository.ts:463-470` | **Visible**. The query hard-codes `sw.role = 'workflow:editor'` and B's `project:personalOwner`. | |
| List filtered by B's personal project | `workflow.service.ts:329-334` → `shared-workflow.repository.ts:454-462` | **Not visible.** This view shows only `workflow:owner` rows of that project. | |
| List filtered by A's personal project | `workflow.service.ts:330-331` | empty for B (B is not the creator and has no global `workflow:read`) | |
| Open | `GET /rest/workflows/:id`, `@ProjectScope('workflow:read')` → `findWorkflowForUser` | **Opens**. The unlicensed branch has no `usedCredentials` (`workflows.controller.ts:255-284`). | |
| Save | `PATCH /rest/workflows/:id`, `@ProjectScope('workflow:update')` → `prepareUpdate` → `findWorkflowForUser(['workflow:update'])` (`workflow.service.ts:620-632`) | **Saves**. Force-save is on and the tamper guard is skipped (see table above). | |
| Run manually | `POST /rest/workflows/:id/run`, `@ProjectScope('workflow:execute')` (`workflows.controller.ts:519-568`) | **Runs** | |
| Credentials at execution | `WorkflowRunner.run` → `CredentialsPermissionChecker.check(workflowId, nodes, userId)` (`workflow-runner.ts:492-496`; `credentials-permission-checker.ts:293-320`) → `findInaccessible` (`:361-421`) | A's credentials **pass**. The "project route" accepts any credential that has a `shared_credentials` row in **any project the workflow is in** (`projectService.findProjectsWorkflowIsIn` → `SharedWorkflowRepository.findProjectIds`; `sharedCredentialsRepository.getFilteredAccessibleCredentials`, `packages/@n8n/db/src/repositories/shared-credentials.repository.ts:103-116`). A's personal project is in that set and owns the credentials. If the home project's personal owner has global `credential:use` (the instance owner), all checks are skipped (`:389-405`). | |
| Credential picker in the editor | `GET /rest/credentials/for-workflow?workflowId=` (`credentials.controller.ts:141-160`) → `findAllCredentialIdsForWorkflow` (`packages/cli/src/credentials/credentials.service.ts:786-798`) | Returns credentials of every project the workflow is in, which includes **all of A's personal credentials**, not only the ones W uses. There is no license check. Frontend caller: `NodeView.vue:921`, `useWorkflowInitialization.ts:118`. | |
| Sub-workflows | `SubworkflowPolicyChecker` (`packages/cli/src/executions/pre-execution-checks/subworkflow-policy-checker.ts`) | Policy is based on the *home project* of parent and child. The default is `workflowsFromSameOwner` (`packages/@n8n/config/src/configs/workflows.config.ts:20-21`). There is no license check. Sharing does not change ownership, so this is unaffected. | |
| Publish / activate | `@ProjectScope('workflow:publish')` (`workflows.controller.ts:453-455`). Triggered runs check credentials with the publisher as acting user (`active-workflow-manager.ts:835`). | Works if `workflow:editor` has `workflow:publish` (per docs, "update" and "run"; flagged **uncertain**, confirm in `role_scope`) | |
| Executions (REST) | `executions.controller.ts:30-32` → `getSharedWorkflowIds({scopes})` | **Visible** (scope-based) | |
| Executions (public API) | `getSharedWorkflowIdsForScopes` | **Not visible** without `feat:sharing` | `workflow-sharing.service.ts:115-123` |
| Delete / share / move | `@ProjectScope('workflow:delete'/'workflow:move')`, `@Licensed('feat:sharing')` | Denied for editor (docs: "Can't share or delete") | |

The owner (A, if A is the instance owner) sees B's workflows anyway through global scopes.

### Team projects without a license

- Creating one: blocked (`project.controller.ts:104`, quota `project.service.ee.ts:492`).
- Adding members through the REST/public API: blocked for `project:admin/editor/viewer` by `isRoleLicensed`
  (`project.service.ee.ts:784,878`).
- **Reading** project relations is not license-gated. If a `team` project and `project_relation` rows
  existed (for example, inserted by our code or left over from a previous license), they would be
  honoured by `findWorkflowForUser`/`getMany`/`userHasScopes`, because `rolesWithScope` ignores the license.
  - **Uncertain:** the frontend sidebar shows the team-project section and the "Shared with you" item only
    when `isTeamProjectFeatureEnabled` (team limit ≠ 0) or folders are enabled
    (`packages/frontend/editor-ui/src/features/collaboration/projects/components/ProjectNavigation.vue:298-317`;
    `projects.store.ts:81-82`).
  - Route `/projects/:projectId/workflows` is guarded by `checkProjectAvailability`, which requires the project
    in `myProjects` (`projects.routes.ts:28-34`). `GET /rest/projects/my-projects` (`project.controller.ts:122-128`)
    has no `@Licensed`.
  - A team project with data could therefore be reachable by URL even if the UI hides it. This was not tested end to end.

## 4. What invited members see without a license

- A member has no global workflow scopes. Their overview lists only workflows reachable through
  `project_relation`, which in practice means their personal project. Docs: "Only the instance owner and the
  user who creates them can access workflows and credentials" (https://docs.n8n.io/hosting/community-edition-features/).
- The member does **not** see the owner's workflows. The owner **does** see the member's workflows
  (global `workflow:read`, §2).
- Frontend gates on `isEnterpriseFeatureEnabled[EnterpriseEditionFeature.Sharing]`:
  - `WorkflowShareModal.ee.vue` (ee) shows an upgrade upsell when unlicensed (gate at `:87-88`, `:287`, `:368`).
  - The "Share" item in the editor menu is shown only when sharing is enabled and the user has the share
    permission (`app/components/MainHeader/ActionsDropdownMenu.vue:145-147,263`).
  - `workflows.ee.store.ts:47` (save share no-op).
  - `useNodeHelpers.ts:146-155`: "foreign credential" detection returns `[]` when unlicensed, so nodes that use
    credentials the user cannot see are not marked read-only.
  - `useCanvasOperations.ts:3647-3655` (credential filtering on copy/export).
  - `WorkflowsView.vue:311-313` (`shareable`).
  - `credentials.store.ts:470,611`.
  - `ResourceFiltersDropdown.vue:167`.
- Sidebar "Personal" and "Shared with you" entries: visible only with the team-project feature **or** folders
  (`ProjectNavigation.vue:298-317`). Registered Community unlocks folders for free
  (https://docs.n8n.io/hosting/community-edition-features/). With folders on, "Shared with you"
  (`/shared/workflows` → `onlySharedWithMe`) is shown and works. Without folders, the route still exists
  (`projects.routes.ts:203-215`), and shared workflows also appear on the Overview.

## 5. Public API (`packages/cli/src/public-api/`)

The public API license middleware is at `packages/cli/src/public-api/public-api-controller.registry.ts:372`.

- `/projects` (all routes): `@Licensed(LICENSE_FEATURES.PROJECT_ROLE_ADMIN)`, that is `feat:projectRole:admin`.
  See `packages/cli/src/public-api/v1/controllers/projects.public.controller.ts:84-86,106-109,135-137,153-155,176-178,210-212,238-240,259-261`.
- `PATCH /users/:userId/role`: `@Licensed('feat:advancedPermissions')` (`users.public.controller.ts:183-185`).
- Workflows: no `@Licensed` on any route (`workflows.public.controller.ts`). `GET /workflows` uses
  `findWorkflowsForUser(['workflow:read'])` (`:266-283`), which is scope-based, so shared workflows appear.
  `GET/PUT /workflows/:id` use `@ProjectScope`.
- **No public share endpoint** for workflows.
- `PUT /workflows/:id/transfer` (`:560-579`): `@ApiKeyScope('workflow:move')` + `@ProjectScope('workflow:move')`.
  It is **not license-gated**. The destination needs `workflow:create` on it (§3).
  - A member can move only to a project where they have `workflow:create`, which in practice is only their own
    personal project.
  - The owner (global project scopes) can move any workflow into any user's personal project. This changes
    ownership. It does not give co-editing.
- Executions: license-aware filter (owner-only when unlicensed), see §3.
- Credentials: changing `isGlobal` needs `feat:sharing` (`credentials.public.controller.ts:300-303`).

## 6. Supported, non-license ways to co-edit

- **Global owner:** sees and edits everything (`hasGlobalScope` short-circuits, §2).
  - There is one owner account. Sharing it is the only fully supported way, and it is poor for audit.
- **Global admin:** same scopes as owner (`global-scopes.ee.ts:225`), but assigning it is gated by
  `feat:advancedPermissions` (`users.controller.ts:202`, `user.service.ts:614`).
  - Docs: Admin is available on self-hosted Business and Enterprise only
    (https://docs.n8n.io/user-management/account-types/, https://docs.n8n.io/user-management/rbac/).
- **Transfer (free):** the owner or the workflow's owner can move a workflow to another personal project. This is
  a handoff, not shared editing.
- **Export/import JSON:** this creates copies, not shared editing.
- Nothing in core lets two members co-edit through supported, licensed-free UI flows. Docs list "Sharing:
  Workflows and credentials" and "Team projects" as not included in Community.

## Implications for our own (non-ee) code

**What would work if our code inserts `shared_workflow(W, B_personal, 'workflow:editor')`** (the same row that
`PUT /share` writes):
- B sees W on Overview and in "Shared with you" (if folders are on).
- B can open, edit, save, run and see executions through unchanged core endpoints and UI.
- A's credentials used by W run fine.
- No core-file change is needed for these paths. They are scope-driven and not license-checked.

**What would differ from licensed sharing (consider before shipping):**
1. **Credential exposure is wider.**
   - Without `feat:sharing`, the save-time tamper guard is skipped (`workflow.service.ts:668`).
   - The credential picker for W lists all of A's personal credentials (`credentials.service.ts:786-798`).
   - The run-time check accepts any credential owned by a project W is in.
   - Result: B can wire **any** of A's credentials into W and run it, for example to send the secret to a server
     that B controls. With the license, `preventTampering` limits this to credentials that are already used.
   - We cannot change `workflow.service.ee.ts`. Mitigation options:
     - (a) Gate this feature so that only users who trust each other share.
     - (b) Add our own non-ee check in a core hook before save. This is a core-file change in
       `workflow.service.ts` or a new non-ee service. Write it from scratch, not adapted from `preventTampering`.
2. **No concurrent-edit protection:** `PATCH` always force-saves when unlicensed (`workflows.controller.ts:334-338`).
   The collaboration write-lock (`validateWriteLock`, `:310`) still applies.
3. `usedCredentials` is not returned on `GET /:id`, so the UI does not mark foreign-credential nodes as read-only.
   This is a cosmetic and security difference (see 1).
4. Public-API execution endpoints still hide B's access (`workflow-sharing.service.ts:115-123`).
5. The UI has no native way to create or remove the rows: the share modal shows an upsell. We need our own UI or API
   to manage them.
   - **Licensing/ToS caution:** this re-implements a paid feature without the license. Whether that is acceptable
     is a legal question. The task said "without bypassing license checks". Writing rows directly re-creates the
     effect of `@Licensed('feat:sharing')` without calling it, so get explicit sign-off.

**`project_relation` rows** (for example, adding B to A's personal project, or a team project):
- These are honoured at read time (`rolesWithScope` is license-blind). This route is riskier:
  - Personal-project semantics assume one `project:personalOwner`.
  - The personal-project list filter keys on `creatorId` (`workflow.service.ts:329-331`).
  - Team-project UI is hidden when the limit is 0.
  - Membership in A's personal project would expose **all** of A's workflows and credentials.
- Prefer per-workflow `shared_workflow` rows.

**Core files we would not need to touch** for basic visibility and editing: `workflows.controller.ts`,
`workflow-finder.service.ts`, `shared-workflow.repository.ts`. Files we must not touch (ee):
`permissions.ee/check-access.ts`, `workflow.service.ee.ts`, `project.service.ee.ts`, `@n8n/permissions/**/*.ee.ts`,
`WorkflowShareModal.ee.vue`.

**Open items to verify on a running instance:**
- `SELECT * FROM role_scope WHERE "roleSlug" IN ('workflow:editor','project:personalOwner')`. This confirms
  `workflow:publish`/`execute` and avoids reading `.ee` files.
- Whether the editor UI shows any warning when `usedCredentials` is absent and the node credential belongs to
  another user.
