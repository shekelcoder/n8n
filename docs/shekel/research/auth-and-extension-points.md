# n8n 2.49.7: authentication and extension points for a plugin

Source: `n8n@2.49.7` tag, this worktree (`fork-main`). All paths are relative to the repo root.
Licensing note: files and directories marked `.ee` are cited only for the location and the
license gate. Their logic is not described here.

## Summary of conclusions

1. **Session = `n8n-auth` cookie holding an HS256 JWT** that `AuthService` signs and validates
   (`packages/cli/src/auth/auth.service.ts`). Payload: `id`, `hash` (first 10 chars of
   sha256 of `email:bcryptPassword[:mfaSecret]`), optional hashed `browserId`, `usedMfa`,
   optional `isEmbed`. A password, email or MFA-secret change invalidates every token; logout
   adds the token to the `invalid_auth_token` table. Cookie: `httpOnly`, `SameSite` from
   `N8N_SAMESITE_COOKIE` (default `lax`), `Secure` from `N8N_SECURE_COOKIE` (default `true`),
   lifetime `N8N_USER_MANAGEMENT_JWT_DURATION_HOURS` (default 168 h).
2. **SAML (`feat:saml`), OIDC (`feat:oidc`), LDAP (`feat:ldap`)** are backend modules gated by
   `@BackendModule({ licenseFlag })`. Their controllers are `.ee` files. Without a license the
   module `init()` does not run, so no SSO routes exist. Core code reads the active method
   through `packages/cli/src/sso.ee/sso-helpers.ts` (an `.ee` file).
3. **`n8n.ready` receives `[server, config]`**: the `Server` (`AbstractServer`) instance, which has
   the public Express app at `server.app`, and the legacy convict config
   (`packages/cli/src/external-hooks.ts:76`, call at `packages/cli/src/abstract-server.ts:388`).
   The docs describe the argument as "app".
4. **A hook can issue the normal auth cookie through non-`.ee` code.** `HooksService`
   (`packages/cli/src/services/hooks.service.ts:30`) exists "to be used by the cloud BE hooks" and
   has `issueCookie(res, person)` (line 63) and `authMiddleware` (line 122). `AuthService.issueCookie`
   is also public (`auth.service.ts:311`). Neither file is `.ee`.
5. **Middleware order:** `n8n.ready` runs **after** `Server.configure()` has registered every
   controller, the settings route, the SPA history fallback and the static handlers. A route
   that a hook adds is appended at the end of the Express stack. It is reachable only when no
   earlier handler answers the request: paths under `/rest/...` that no controller owns work
   (the SPA fallback skips `/rest`), and top-level paths work if they are listed in
   `N8N_ADDITIONAL_NON_UI_ROUTES`. A hook cannot pre-empt `/signin` or `POST /rest/login`
   without changing Express internals.
6. **No trusted-header / reverse-proxy auth exists** in 2.49 (no `x-forwarded-user`,
   `remote-user`, forward-auth code). `inbound-auth-core` / "trusted source" is OAuth2 bearer-JWT
   auth for the public API and credentials, not browser sessions.
7. **The backend module system is closed**: module names are a fixed enum and are loaded only from
   n8n's own `dist/modules` directory or from a built-in map. Third-party modules cannot be added
   by configuration.
8. **External hooks are documented and actively extended** (new hooks such as `otel.configure`
   and `workflow.deactivate` landed in 2026). No deprecation notice was found in code or docs.

---

## 1. Sign-in today

### 1.1 The auth cookie and JWT

| Item | Location |
|---|---|
| Cookie name `n8n-auth` | `packages/cli/src/constants.ts:76` (`AUTH_COOKIE_NAME`) |
| JWT payload type `AuthJwtPayload` (`id`, `hash`, `browserId?`, `usedMfa?`, `isEmbed?`) | `packages/cli/src/auth/auth.service.ts:26-37` |
| Strict payload type check `isIssuedJWT` (also requires `exp`) | `auth.service.ts:52-64` |
| Issue: `issueCookie()` → `setAuthCookie()` → `issueJWT()` | `auth.service.ts:311-362` |
| Users-quota check in `setAuthCookie` (non-owner blocked if `!license.isWithinUsersLimit()`) | `auth.service.ts:336-339` |
| Cookie flags: `maxAge = jwtExpiration`, `httpOnly: true`, `sameSite`, `secure` | `auth.service.ts:342-348` |
| `hash` = `sha256(email:password[:mfaSecret])`, base64, first 10 chars | `auth.service.ts:588-594` |
| `browserId` stored as sha256 of the `browser-id` header value | `auth.service.ts:355` |
| Sign with token purpose `'session'` (JWT `aud` derived from the purpose) | `auth.service.ts:359`, `packages/@n8n/backend-services/src/services/jwt.service.ts:67-72` |
| Validate: invalid-token table → `jwt.verify` (HS256) → user lookup → `disabled` check → hash compare | `auth.service.ts:165-173, 454-482` |
| Browser-id check only when the token carries a `browserId` claim; some GET endpoints skip it | `auth.service.ts:437-452`, skip list `118-157` |
| Auto-refresh when the token is near expiry | `auth.service.ts:496-510`, `600-608` |
| Logout: token inserted into `invalid_auth_token` | `auth.service.ts:294-308`, `packages/cli/src/controllers/auth.controller.ts:295-304` |
| Request middleware `createAuthMiddleware({allowSkipMFA, allowSkipPreviewAuth, allowUnauthenticated})` | `auth.service.ts:160-221` |
| Cheap asset auth (signature only, no DB) | `auth.service.ts:227-250` |

Invalidation: the `hash` claim binds the token to the current email, bcrypt password hash and
MFA secret. A change to any of them makes every older token fail at `auth.service.ts:473`.
`user.disabled = true` also fails validation (`auth.service.ts:471`).

Implication for a passwordless user: `createJWTHash` works when `password` is `null`
(`[email, null].join(':')`), so a user without a password can still hold a valid session.
(Inferred from `auth.service.ts:588-594`; not tested.)

### 1.2 Secret and duration settings

| Env var | Default | Location |
|---|---|---|
| `N8N_USER_MANAGEMENT_JWT_SECRET` | empty → derived from the encryption key, then persisted as deployment key `signing.jwt` | `packages/@n8n/config/src/configs/user-management.config.ts:134-135`; derivation and DB persistence `packages/@n8n/backend-services/src/services/jwt.service.ts:23-64`; called at `packages/cli/src/commands/start.ts:248` |
| `N8N_USER_MANAGEMENT_JWT_DURATION_HOURS` | 168 | `user-management.config.ts:138-139` |
| `N8N_USER_MANAGEMENT_JWT_REFRESH_TIMEOUT_HOURS` | 0 (= 25 % of duration), `-1` = never | `user-management.config.ts:152-163` |
| `N8N_SECURE_COOKIE` | true | `packages/@n8n/config/src/configs/auth.config.ts:12-13` |
| `N8N_SAMESITE_COOKIE` | `lax` | `auth.config.ts:16-17` |
| `N8N_INVITE_LINKS_EMAIL_ONLY` | false | `user-management.config.ts:148-149` |
| `N8N_MFA_ENABLED` | true | `packages/cli/src/mfa/helpers.ts:5`; docs below |

Docs: https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/use-environment-variables/user-management-and-2fa.md

### 1.3 Login controller (email/password)

- `POST /rest/login` (`skipAuth`, IP + per-email rate limit): `packages/cli/src/controllers/auth.controller.ts:61-114`.
  Flow: read `getCurrentAuthenticationMethod()` → `EmailAuthHandler.handleLogin` → block SSO users
  when SAML/OIDC is the method (except owner or `settings.allowSSOManualLogin`, lines 123-137) →
  if the method is not `email`, try the handler for that method (LDAP) → MFA check → `issueCookie(res, person, person.mfaEnabled, req.browserId)` (line 103).
- `GET /rest/login` returns the current user: `auth.controller.ts:197-209`.
- `EmailAuthHandler` (bcrypt compare, LDAP hint): `packages/cli/src/auth/handlers/email.auth-handler.ts:11-43`.
- `AuthHandlerRegistry` collects `@AuthHandler()` classes (type `password` only today):
  `packages/cli/src/auth/auth-handler.registry.ts:15-115`; initialised at `packages/cli/src/commands/start.ts:315-316`.
- MFA: `packages/cli/src/controllers/mfa.controller.ts` (`/rest/mfa/*`), registered only if
  `N8N_MFA_ENABLED` (`packages/cli/src/server.ts:166-169`). Enforcement for all users is licensed
  (`feat:mfaEnforcement`, `packages/@n8n/constants/src/index.ts:20`).
- Owner setup: `POST /rest/owner/setup` (`skipAuth`) → issues the cookie
  (`packages/cli/src/controllers/owner.controller.ts:25-30`). Alternative: `N8N_INSTANCE_OWNER_MANAGED_BY_ENV`
  + `N8N_INSTANCE_OWNER_*` (`packages/@n8n/config/src/configs/instance-settings-loader.config.ts:10`; docs page above).

### 1.4 Invitations

- `POST /rest/invitations` (scope `user:create`): `packages/cli/src/controllers/invitation.controller.ts:17,35-43`
  → `UserService.inviteUser` (`packages/cli/src/services/user.service.ts:572`) → `inviteUsers` creates
  "user shells" (person rows with no password) and calls `sendEmails`.
- Invite link: `${baseUrl}/signup?token=<JWT purpose 'invite', {inviterId, inviteeId}, 90d>`
  (`user.service.ts` `createInviteAcceptUrl`, about line 322).
- Without SMTP: `UserManagementMailer.isEmailSetUp = mode === 'smtp' && host !== ''`
  (`packages/cli/src/user-management/email/user-management-mailer.ts:79`); `invite()` returns
  `{ emailSent: false }` (line 89). The API response then contains `inviteAcceptUrl` for manual
  copy, unless `N8N_INVITE_LINKS_EMAIL_ONLY=true` or SSO is the method (`user.service.ts` `sendEmails`, about lines 284-289).
  SMTP is therefore **not** required.
- Accept: `GET /rest/resolve-signup-token` (`auth.controller.ts:212-292`) and
  `POST /rest/invitations/accept` (`invitation.controller.ts:118-157`) set name + password and
  issue the cookie (line 96). Both reject invite links when SSO is the method.
- Admin invite requires `feat:advancedPermissions` (`user.service.ts:614`). Users quota check
  `user.service.ts:598`.

### 1.5 Tables

- `user` (single-table inheritance on `kind`: `person` | service account):
  `packages/@n8n/db/src/entities/user.ts:42-90` (`id` uuid, `kind`, `roleSlug`→`role`, `disabled`,
  `settings` JSON, `mfaEnabled`, `mfaRecoveryCodes`). Person columns: `packages/@n8n/db/src/entities/person.ts:19-62`
  (`email` lower-cased, `firstName`, `lastName`, `password` nullable, `personalizationAnswers`,
  `mfaSecret`, `lastActiveAt`, relation `authIdentities`).
- `auth_identity`: `packages/@n8n/db/src/entities/auth-identity.ts:7-35` — PK (`providerId`, `providerType`),
  `userId`. `providerType` values: `'ldap' | 'email' | 'saml' | 'oidc' | 'token-exchange'`
  (`packages/@n8n/db/src/entities/types-db.ts:337-339`).

### 1.6 Global roles

Built-in global roles: `global:owner`, `global:admin`, `global:member`, `global:chatUser`,
`global:agent` (`packages/@n8n/db/src/constants.ts:52-56`).
License gates:
- Inviting as `global:admin` → `feat:advancedPermissions` (`user.service.ts:614`).
- `PATCH /rest/users/:id/role` → `@Licensed('feat:advancedPermissions')` (`packages/cli/src/controllers/users.controller.ts:200-202`).
- `UserService.changeUserRole` gates only custom roles; built-in roles are assignable from
  every entry point (SSO/SCIM provisioning, token exchange) — comment at `user.service.ts` `changeUserRole`.
- Custom roles → `licenseState.isCustomRolesLicensed()` (`packages/cli/src/services/frontend.service.ts`).

---

## 2. SAML, OIDC, LDAP

| Method | Path | Gate |
|---|---|---|
| SAML | `packages/cli/src/modules/sso-saml/` (controller `saml.controller.ee.ts`, service `saml.service.ee.ts`) | `@BackendModule({ name: 'sso-saml', licenseFlag: 'feat:saml' })` `sso-saml.module.ts:5`; route middlewares `samlLicensedMiddleware` / `samlLicensedAndEnabledMiddleware` (`middleware/saml-enabled-middleware.ts`); routes under `/rest/sso/saml` |
| OIDC | `packages/cli/src/modules/sso-oidc/` (`oidc.controller.ee.ts`, `oidc.service.ee.ts`) | `@BackendModule({ name: 'sso-oidc', licenseFlag: 'feat:oidc' })` `sso-oidc.module.ts:5`; `@Licensed('feat:oidc')` on each route; routes under `/rest/sso/oidc` (`/login`, `/callback`) |
| LDAP | `packages/cli/src/modules/ldap.ee/` | `@BackendModule({ name: 'ldap', licenseFlag: 'feat:ldap' })` `ldap.module.ts:4`; `@Licensed('feat:ldap')` on routes |
| SCIM | `packages/cli/src/modules/scim/` | `licenseFlag: 'feat:scim'` `scim.module.ts:16` |
| Token exchange (embed) | `packages/cli/src/modules/token-exchange/` | `licenseFlag: LICENSE_FEATURES.TOKEN_EXCHANGE` (`feat:tokenExchange`) `token-exchange.module.ts:7-9` |

Module license gate mechanism (non-`.ee`): `ModuleRegistry.initModules` skips `init()` when the
`licenseFlag` is not licensed (`packages/@n8n/backend-common/src/modules/module-registry.ts:235-240`).
License flag constants: `packages/@n8n/constants/src/index.ts:14-20,36,58,63`.

Auth-method selection: the legacy convict key `userManagement.authenticationMethod`
(`packages/cli/src/config/schema.ts:24-28`), persisted to the settings table and read/written by
helpers in `packages/cli/src/sso.ee/sso-helpers.ts` (`getCurrentAuthenticationMethod`,
`isSamlCurrentAuthenticationMethod`, `isOidcCurrentAuthenticationMethod`,
`isLdapCurrentAuthenticationMethod`, `isSsoCurrentAuthenticationMethod`,
`isEmailCurrentAuthenticationMethod`, `setCurrentAuthenticationMethod`; license checks via
`LicenseState.isSamlLicensed()` / `isOidcLicensed()`). (`.ee` file: logic not described.)

Non-`.ee` core files that import `sso.ee/sso-helpers`:
`controllers/auth.controller.ts`, `controllers/invitation.controller.ts`,
`controllers/password-reset.controller.ts`, `controllers/me.controller.ts`,
`services/user.service.ts`, `services/frontend.service.ts`, `services/email-change.service.ts`,
`instance-settings-loader/loaders/sso/sso.instance-settings-loader.ts`,
`modules/sso-saml/saml-helpers.ts`, `modules/sso-saml/middleware/saml-enabled-middleware.ts`,
`modules/scim/scim-sso.service.ts` (all under `packages/cli/src/`).

### Frontend login UI decision

- Backend sends `userManagement.authenticationMethod`, `sso.{saml,ldap,oidc}.loginEnabled`,
  `sso.oidc.loginUrl`, `enterprise.{saml,ldap,oidc}` in public settings
  (`packages/cli/src/services/frontend.service.ts:730-770`). Per request, `getSettings()` rewrites
  `userManagement.authenticationMethod` (line 507), `enterprise.*` from the license (lines 555-590),
  and `sso.*.loginEnabled` only when licensed (lines 598-618). `sso.oidc.loginUrl` is set once at
  init (line 293).
- Editor: `showSsoLoginButton` = (SAML login enabled AND `enterprise.saml` AND method `saml`) OR
  (OIDC login enabled AND `enterprise.oidc` AND method `oidc`)
  (`packages/frontend/editor-ui/src/features/settings/sso/sso.store.ts:25-33`). The button navigates
  to `getSsoLoginUrl()`: for OIDC, `oidc.loginUrl` + `?redirect=` (lines 43-56).
  Used in `packages/frontend/editor-ui/src/features/core/auth/views/SigninView.vue:61,182`.

---

## 3. Extension points

### 3.1 External hooks (`EXTERNAL_HOOK_FILES`)

- Config: `EXTERNAL_HOOK_FILES` (colon-separated) and `EXTERNAL_HOOK_FILES_SEPARATOR`
  (`packages/@n8n/config/src/configs/external-hooks.config.ts:271-287`).
- Loader: `ExternalHooks.init()` does `require(hookFilePath)` for each file, then flattens
  `{ resource: { operation: [fn...] } }` to `resource.operation` (`packages/cli/src/external-hooks.ts:207-236`).
  A load error is fatal at startup (lines 216-223).
- Called from `BaseCommand.initExternalHooks()` (`packages/cli/src/commands/base-command.ts:557-560`),
  in `start` at `packages/cli/src/commands/start.ts:294` — before module init (line 306), before
  `AuthHandlerRegistry.init()` (line 316) and before `server.start()` (line 457).
- Run: each hook function is called with `this = { dbCollections }` (`User` = person table via
  `forCloudHooks()`, `Settings`, `Credentials`, `Workflow`); an error is logged, reported and
  re-thrown (`external-hooks.ts:242-266`).
- Full hook list in 2.49.7 (`external-hooks.ts:75-172`):
  `n8n.ready [server: AbstractServer, config: Config]`, `n8n.stop`, `worker.ready`,
  `activeWorkflows.initialized`, `agent.preExecute [agentId]`,
  `credentials.create|update [ICredentialsDb]`, `credentials.delete [id]`,
  `frontend.settings [FrontendSettings]`, `mfa.beforeSetup [user]`,
  `oauth1.authenticate [options, {oauth_callback}]`, `oauth2.authenticate [options]`,
  `oauth2.callback [options]`, `oauth2.dynamicClientRegistration [{redirect_uris}]`,
  `otel.configure [api]`, `tag.beforeCreate|afterCreate|beforeUpdate|afterUpdate [tag]`,
  `tag.beforeDelete|afterDelete [tagId]`, `user.deleted [PublicUser]`,
  `user.profile.beforeUpdate [userId, currentEmail, payload]`,
  `user.profile.update [currentEmail, PublicUser]`, `user.password.update [email, password]`,
  `user.invited [emails]`, `workflow.create|afterCreate|activate|deactivate|update|afterUpdate [wf, ctx, actor?]`,
  `workflow.delete|afterDelete|afterArchive|afterUnarchive [workflowId, actor?]`,
  `workflow.preExecute [workflow, mode, ctx, source?]`,
  `workflow.postExecute [runData, workflowData, executionId, ctx]`.
- `n8n.ready` call site: `packages/cli/src/abstract-server.ts:388` —
  `await this.externalHooks.run('n8n.ready', [this, config])`, skipped in tests. `this` is the
  `Server` instance; `server.app` is the `readonly` Express application (`abstract-server.ts:45`).
  `server.server` (the `http.Server`) is `protected` in TypeScript but present at runtime
  (line 43). `config` is the legacy convict object (`packages/cli/src/config`).
- `frontend.settings` runs once, at `Server.configure()` start (`packages/cli/src/server.ts:203-205`),
  with the cached settings object. Fields that `getSettings()` recomputes per request (see §2)
  overwrite hook changes.
- Docs (supported, documented): https://docs.n8n.io/deploy/host-n8n/configure-n8n/external-hooks.md
  — lists `n8n.ready` with argument "app" and purpose "register custom API endpoints"; `this.dbCollections`
  is documented. No license or deprecation statement on the page. Env vars page:
  https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/use-environment-variables/external-hooks.md
- `HooksService` (non-`.ee`): `packages/cli/src/services/hooks.service.ts:26-140`. Comment: "Exposes
  functionality to be used by the cloud BE hooks. DO NOT DELETE or RENAME any of the methods".
  Methods: `inviteUsers`, `issueCookie(res, person)` (calls `authService.issueCookie(res, person, person.mfaEnabled)` — no `browserId`),
  `findOneUser`, `saveUser`, `updateSettings`, `workflowsCount`, `credentialsCount`,
  `settingsCount`, `authMiddleware` (comment: "Add auth middleware to routes injected via the hooks"),
  `getRudderStackClient`, `dbCollections`. `docs/backend/how-n8n-runs.md` ("n8n Cloud" section)
  states the Cloud control plane loads hooks that import `HooksService`, and that moving it breaks Cloud.
- Frontend external hooks: `EXTERNAL_FRONTEND_HOOKS_URLS` (semicolon-separated)
  (`packages/@n8n/config/src/index.ts:313-315`) adds `<script nonce=… src=…>` tags after `</title>`
  in the generated `index.html` (`packages/cli/src/commands/start.ts:160-203`). This runs on every
  editor page, including `/signin`, without forking editor-ui.

### 3.2 Backend module system

- `ModuleRegistry` (`packages/@n8n/backend-common/src/modules/module-registry.ts`). Default modules
  list lines 45-101; `N8N_ENABLED_MODULES` / `N8N_DISABLED_MODULES`
  (`packages/@n8n/backend-common/src/modules/modules.config.ts:69-77`) accept only names in the
  fixed `MODULE_NAMES` enum (lines 5-57; unknown name → `UnknownModuleError`).
- Load path: `n8n/dist/modules/<name>/<name>.module.js` or `<name>.ee/…`, resolved from
  `require.resolve('n8n/package.json')` (`module-registry.ts:21-22, 144-197`), or from the built-in
  `packagedModules` map (`packages/cli/src/modules/modules.manifest.ts:8-31`).
  **No way to load a module from outside n8n's install directory** (short of overwriting files in
  `dist/modules`, which is not supported).
- Modules can register controllers (they `import` a `@RestController` file in `init()`, e.g.
  `sso-oidc.module.ts`), entities, settings, system tasks.
- `inbound-auth-core` (`packages/cli/src/modules/inbound-auth-core/`, not `.ee`): a default module that
  owns the `trusted_source` / `trusted_source_identity` tables and binds `@n8n/inbound-auth`
  contracts (`inbound-auth-core.module.ts:18-103`). A trusted source is "a stored authentication
  authority that n8n trusts to identify users", type `'oauth2'` only
  (`database/entities/trusted-source.entity.ts`); `Oauth2BearerDriver` verifies
  `Authorization: Bearer` JWTs against discovered JWKS (`oauth2-bearer.driver.ts`). It registers
  `PublicApiOAuthStrategy` into `AuthStrategyRegistry` (public API only). The management API
  `/rest/trusted-sources` ships dark behind `N8N_ENV_FEAT_TRUSTED_SOURCES_API_ENABLED`
  (`inbound-auth-core.module.ts:73-77`); create/update are `@Licensed('feat:trustedSourceManage')`
  (`trusted-source.controller.ts:115-116,136-137`). **Not related to browser sessions or header auth.**
- `AuthStrategyRegistry` (`packages/@n8n/backend-services/src/services/auth-strategy.registry.ts`)
  is used by the public API and MCP (`packages/cli/src/public-api/public-api-controller.registry.ts:60`,
  `packages/cli/src/modules/mcp/mcp-api-key.service.ts:32`), not by `/rest` controllers, which use
  `AuthService.createAuthMiddleware` per route (`packages/cli/src/controller.registry.ts:217-231`).

### 3.3 Trusted-header / reverse-proxy auth

Search for `x-forwarded-user`, `remote-user`, `remote_user`, `FORWARD_AUTH`, `trustedHeader`,
`trusted-header`, `x-auth-request`, `proxy auth` in `packages/cli/src`, `@n8n/config`,
`@n8n/backend-common`, `@n8n/backend-services`: **no matches** related to inbound user auth
(only outbound/AI "proxy auth"). `N8N_PROXY_HOPS` only sets Express `trust proxy`
(`abstract-server.ts:95-96`, `packages/@n8n/config/src/index.ts:280-282`).

### 3.4 Getting DI services from a hook file

- `@n8n/di` keeps its registry in module-level state: `const instances = new Map()`
  (`packages/@n8n/di/src/di.ts:25`) and `export const Container = new ContainerClass()` (line 152).
  A second copy of `@n8n/di` (different resolved path) gives a second, empty container; and a second
  copy of a service class (e.g. `AuthService`) is a different token. Both lead to new, unconfigured
  instances or DI errors.
- n8n's CLI is CommonJS (`packages/@n8n/typescript-config/tsconfig.common.json:6`, `bin/n8n` uses
  `require`). The hook file is loaded by `require(path)` (`external-hooks.ts:214`), so bare
  `require('@n8n/di')` in the hook resolves from the hook file's directory and normally fails.
- Docker image layout: n8n is at `/usr/local/lib/node_modules/n8n` with a pnpm `node_modules`
  (`docker/images/n8n/Dockerfile` `COPY --link ./compiled /usr/local/lib/node_modules/n8n`); direct
  deps (`@n8n/di`, `@n8n/db`, `@n8n/backend-common`, `express`, …) are symlinks in
  `n8n/node_modules`. Node resolves symlinks to real paths, so resolving from n8n's directory gives
  the same module instance as n8n uses.
- Ways to resolve the same instance (not run here; standard Node behaviour):
  - `require.main.require('@n8n/di')` (`require.main` is `n8n/bin/n8n`, so lookup starts in `n8n/bin` then `n8n/node_modules`), or
  - `require(require.resolve('@n8n/di', { paths: [n8nDir] }))` with `n8nDir = path.dirname(require.resolve('n8n/package.json', { paths: [path.dirname(require.main.filename)] }))`.
  - CLI internal classes are not exported via package `exports` (`packages/cli/package.json`: `main: dist/index`, no `exports`), so a deep path works:
    `require(path.join(n8nDir, 'dist/services/hooks.service.js')).HooksService`, then
    `Container.get(HooksService)`. Same for `dist/auth/auth.service.js`.
  - Prefer calling `Container.get` inside the hook function (at `n8n.ready`), not at file load time:
    the file is required before DB/module init (`start.ts:294`).
- `@n8n/db` exports `PersonRepository`, `UserRepository`, `AuthIdentity`, `GLOBAL_MEMBER_ROLE` etc.
  The hook context already exposes `this.dbCollections.User` (person table).

### 3.5 Express middleware order and `n8n.ready`

Order of registration (`AbstractServer.start`, `packages/cli/src/abstract-server.ts:276-390`, and
`Server.configure`, `packages/cli/src/server.ts:196-568`):

1. (optional) apps hosting dispatcher (`abstract-server.ts:211-221`); health `/healthz` + DB-ready gate (`setupHealthCheck`, lines 151-183, called in `init()` line 259).
2. Sentry error handler, push server, `compression`, `rawBodyReader` (lines 283-288).
3. Webhook/form/MCP routes (lines 291-349).
4. Bot filter (lines 354-369), dev CORS, `bodyParser` (line 376).
5. `Server.configure()`: Prometheus, `frontend.settings` hook (server.ts:205), PostHog,
   `cookieParser` (230), browser-id header → `req.browserId` (233-236), CSP middleware (245-253),
   public API routers (259-260), push handler, **`ControllerRegistry.activate(app)`** (294) — each
   controller mounts a router at `/rest/<prefix>` with per-route auth middleware, agent-webhook
   fallback (297), `/rest/options/timezones`, `/rest/settings` (599-615), preset-credentials
   endpoint, authenticated icon/schema/type routes, `/types/*` deny (590-596), then **the SPA
   fallback `historyApiHandler` + `express.static`** at `/` (559-564).
6. `n8n.ready` (abstract-server.ts:388). Then `markAsReady()` (server.ts:148).

Consequences:
- A hook's `server.app.get/use(...)` lands after step 5. It still runs for requests no earlier
  handler ends: `historyApiHandler` calls `next()` for non-GET, non-HTML, or paths matching
  `nonUIRoutesRegex` (`/rest`, `/assets`, `/healthz`, …, plus `N8N_ADDITIONAL_NON_UI_ROUTES`)
  (server.ts:474-491, 528-557); `express.static` falls through on a missing file. Controller
  routers fall through on unmatched paths. So `/rest/shekel-sso/callback` (if no core controller
  uses the `/rest/shekel-sso` prefix) reaches a hook route, with `req.cookies`, parsed body and
  `req.browserId` already set. A top-level path such as `/shekel-sso/callback` with
  `Accept: text/html` gets `index.html` unless it is listed in `N8N_ADDITIONAL_NON_UI_ROUTES`
  (`packages/@n8n/config/src/configs/endpoints.config.ts:226-228`).
- A hook cannot intercept `GET /signin` (served by `historyApiHandler`) or `POST /rest/login`
  (controller) by appending. Doing so would need either reordering Express 5 internals
  (`app.router.stack`; express 5.1.0 per `pnpm-workspace.yaml:220`) or wrapping the `http.Server`
  `'request'` listener via `server.server`. Both are undocumented internals (uncertain stability).
- Authentication of `/rest` routes is per route (`controller.registry.ts:217-231`), not a global
  `/rest` middleware, so a hook route has no auth unless it adds `HooksService.authMiddleware`.
- `AbstractServer.start` is also used by the webhook process; `n8n.ready` fires there too.

### 3.6 Community packages (nodes)

- Community packages are loaded as node/credential packages by `LoadNodesAndCredentials` with
  `LazyPackageDirectoryLoader` / `PackageDirectoryLoader` (`packages/cli/src/load-nodes-and-credentials.ts:215-235, 369`).
  The loader only instantiates `INodeType` / `ICredentialType` classes
  (`packages/core/src/nodes-loader/directory-loader.ts:152-168, 265`) via
  `loadClassInIsolation` (`packages/core/src/nodes-loader/load-class-in-isolation.ts:4-17`, a `vm`
  context that still receives the real `require`).
- The node API gives execution-time functions only (inputs, credentials, helpers); there is no
  hook into the Express app, `AuthService`, startup order or the login flow. Lazy packages are
  `require`d only when a node is first needed, so even top-level side effects run at an
  unpredictable time, after the server already handles requests. Webhook nodes only get the
  `/webhook/*` and `/form/*` routes, which are mounted before `cookieParser` (abstract-server.ts:291-333)
  and serve workflow output, not session issuance. Writing a session cookie from a node would need
  the same internal DI tricks as §3.4, without any supported entry point.

### 3.7 Influencing the login page without forking editor-ui

- `EXTERNAL_FRONTEND_HOOKS_URLS` injects scripts into every editor page, including `/signin`
  (§3.1). The script gets the CSP nonce (`start.ts:166-170`). A same-origin script URL is the
  safer choice; whether a cross-origin `src` passes the default CSP was not verified.
- `frontend.settings` hook: changes to `sso.oidc.loginUrl` / `sso.oidc.loginEnabled` survive (not
  recomputed without the OIDC license), but the SSO button also needs `enterprise.oidc` and
  `authenticationMethod === 'oidc'`, which `getSettings()` rewrites from the license on each call
  (`frontend.service.ts:507, 555-566`). So the hook alone cannot show the built-in SSO button.
- `/signin` cannot be redirected by an appended hook route (§3.5).

---

## 4. Changes in 2.49 regarding hooks

- Recent commits to `packages/cli/src/external-hooks.ts` / `hooks.service.ts` (git log):
  `otel.configure` hook added (721a3db880, 2026-11-02); `workflow.deactivate` (697174f3f8, 2026-07-24);
  actor identity and workflow context for lifecycle hooks (efa86c697b, 5a59466e8f); person/service-account
  refactors changed `dbCollections.User` to the person table (`forCloudHooks()`,
  `packages/@n8n/db/src/repositories/person.repository.ts:251-253`).
- No deprecation of external hooks in `packages/cli/src/deprecation/deprecation.service.ts` or on the
  docs page. Only related v3 note on the docs page: `N8N_PRE_EXECUTE_ERROR_CREATES_EXECUTION` is
  removed in 3.0.0.
- `docs/backend/how-n8n-runs.md` ("n8n Cloud") lists the external hooks and `HooksService` as a
  contract that n8n Cloud depends on, which suggests they stay. (Inference; no explicit support promise.)
- v3 (`.github/DEVELOPING_V3.md`) is planned for about October 2026 on a `3.x` branch; nothing there
  mentions hooks.

---

## Implications for a plugin

- A hook file (`EXTERNAL_HOOK_FILES`) can, at `n8n.ready`, add routes to `server.app` under an
  unused `/rest/<prefix>/...` path, look up or create a `Person` via `@n8n/db` repositories or
  `this.dbCollections.User`, and set the standard `n8n-auth` cookie with the non-`.ee`
  `HooksService.issueCookie` (or `AuthService.issueCookie`), resolving `@n8n/di` and the CLI
  classes from n8n's own install directory to share the single container.
- Cookies issued without a `browserId` skip the browser-binding check (`auth.service.ts:445-447`);
  `HooksService.issueCookie` sets `usedMfa = person.mfaEnabled`.
- The plugin cannot reorder itself before `/signin` or `POST /rest/login` without touching Express
  internals; login-page changes are possible through `EXTERNAL_FRONTEND_HOOKS_URLS`.
- None of this uses SAML/OIDC/LDAP code or license flags; `authenticationMethod` stays `email`,
  so password login and invite links remain active.
