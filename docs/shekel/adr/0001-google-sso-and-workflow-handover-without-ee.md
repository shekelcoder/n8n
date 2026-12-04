# 0001: Google sign-in through an external-hook plugin, and workflow handover instead of licensed sharing

- **Status:** Accepted by the CTO on 2026-11-28, with the SSO-only rules, personal API keys blocked and the allowed-groups settings page added the same day. Amended on 2026-12-04 with facts found while building the plugin (see "Amendments").
- **Date:** 2026-11-26
- **Deciders:** CTO
- **Base:** `fork-main` at `n8n@2.49.7`
- **Research behind this ADR:** [`../research/auth-and-extension-points.md`](../research/auth-and-extension-points.md),
  [`../research/sharing-and-projects.md`](../research/sharing-and-projects.md). The paths below are from those notes.
  The `HooksService`, `n8n.ready` and `@Licensed('feat:sharing')` lines were re-checked by hand.
- **Deployment context:** Ops ADR 0058. n8n is served only on the tailnet at `https://n8n.shekel.africa`, behind nginx,
  with `N8N_LISTEN_ADDRESS=127.0.0.1`. Two exact `POST /webhook/...` paths stay public on `igbese.shekel.africa`.

## Context

We want staff to sign in to n8n with their Google Workspace account (`shekel.africa`). We want invited
staff to work on workflows they are given. We don't hold an n8n Enterprise license.

### Licensing (the constraint that decides everything else)

From `LICENSE.md` and `LICENSE_EE.md` at the repository root:

- Code outside `.ee` files and folders is under the **Sustainable Use License**. We may use and modify it "only for
  [our] own internal business purposes". We must not remove or hide license notices. Modified copies must say they
  are modified (`FORK.md` does that).
- Files with `.ee.` in the name, or in a `.ee` folder, are under the **n8n Enterprise License**. They "may only be
  used in production, if you … hold a valid n8n Enterprise license". Changes to them belong to n8n and need the same
  license.
- `LICENSE.md` also says that "Content of branches other than the main branch (i.e. "master") are not licensed".
  Release tags sit on release branches. That is open point O1.

The rules that follow:

1. We do not remove, stub, bypass or patch any license check. We do not point n8n at a fake license server.
2. We do not copy or adapt `.ee` code. The research notes cite `.ee` files only by path and gate.
3. We may write our own code, in our own files, for internal use.
4. **A further rule we draw from 1:** we do not use our own code to produce the exact effect that a license gate
   exists to stop. For example, our code must not write the rows that the gated share endpoint would write. Doing
   that is a bypass, even if no license check is edited.

Note: Community n8n itself runs some `.ee` files on its normal, ungated paths. Examples are the per-request access
check `packages/cli/src/permissions.ee/check-access.ts` and `EnterpriseWorkflowService.transferWorkflow`, which the
ungated `PUT /rest/workflows/:id/transfer` uses. We use those only as n8n ships them, through n8n's own endpoints. We
never call them from our code.

### What n8n does today (2.49.7)

**Sign-in.** `POST /rest/login` checks email and bcrypt password, then MFA. It then sets the `n8n-auth` cookie:
`AuthService.issueCookie` in `packages/cli/src/auth/auth.service.ts:311`. The cookie is an HS256 JWT holding:

- `id`;
- `hash`, a sha256 of email, password hash and MFA secret;
- an optional hashed `browserId`;
- `usedMfa`.

A token stops working when:

- the password, email or MFA secret changes;
- the user is `disabled` (`auth.service.ts:471`);
- the token is on the invalid-token list.

The lifetime is `N8N_USER_MANAGEMENT_JWT_DURATION_HOURS`, 168 h by default.

The owner invites users with `UserService.inviteUser` (`packages/cli/src/services/user.service.ts:572`). The invite
link is `/signup?token=…`. If SMTP is not set up, the response returns the link for manual copying. Inviting an
**admin** needs `feat:advancedPermissions` (`user.service.ts:614`). Members are free.

**SAML, OIDC and LDAP are all Enterprise.** They are the backend modules `modules/sso-saml` (`feat:saml`),
`modules/sso-oidc` (`feat:oidc`) and `modules/ldap.ee` (`feat:ldap`). Each is gated by
`@BackendModule({ licenseFlag })`, so without the license the module never starts. The helpers in
`packages/cli/src/sso.ee/sso-helpers.ts` choose the method. We use none of them. Our `authenticationMethod` stays
`email`.

**Sharing.** Each user has a personal project. Access goes through `shared_workflow` and `shared_credentials` rows
that give a project a role (`workflow:owner` / `workflow:editor`, `credential:owner` / `credential:user`). Without a
license:

- `PUT /rest/workflows/:id/share` and `PUT /rest/credentials/:id/share` are `@Licensed('feat:sharing')`
  (`packages/cli/src/workflows/workflows.controller.ts:570`, `credentials.controller.ts:569`).
- Team projects need `feat:projectRole:admin` and `quota:maxTeamProjects`, and that quota is 0 without a license.
- A member sees only their personal project. The global **owner** sees and edits every workflow.
- `PUT /rest/workflows/:id/transfer` ("Move") needs only `@ProjectScope('workflow:move')`. It is **not** license-gated
  (`workflows.controller.ts:653-683`).
- The read path does **not** check the license. A `workflow:editor` row would be honoured if it existed.
  Unlicensed, n8n also skips the save-time check that stops an editor from attaching new credentials
  (`workflow.service.ts:668`). The credential picker would then list all of the owner's credentials
  (`credentials.service.ts:786`).

**Extension points.** `EXTERNAL_HOOK_FILES` loads our own JavaScript into the n8n process. This is documented at
https://docs.n8n.io/deploy/host-n8n/configure-n8n/external-hooks.md, and the research found no deprecation:

- `n8n.ready` receives `[server, config]` (`packages/cli/src/external-hooks.ts:76`, `abstract-server.ts:388`). The
  Express app is `server.app`.
- The hook runs after every n8n route and the editor catch-all are in place. So a hook route works only on an
  unused `/rest/<prefix>/...` path, and it is unauthenticated unless it adds auth itself.
- `HooksService` (`packages/cli/src/services/hooks.service.ts`, not `.ee`) exists for n8n Cloud's own hooks
  ("DO NOT DELETE or RENAME"). It has `issueCookie(res, person)` (line 63) and `authMiddleware` (line 122).
- `EXTERNAL_FRONTEND_HOOKS_URLS` adds our script to every editor page, including `/signin`.
- The backend module system loads only n8n's own modules.
- Community node packages cannot add routes or middleware. They run only inside workflow executions.

## Decision

### Part A: SSO. An external-hook plugin, `@shekel/n8n-google-sso`, with no core changes

```mermaid
sequenceDiagram
  participant B as Browser (on tailnet)
  participant X as nginx (n8n.shekel.africa)
  participant N as n8n + our hook
  participant G as Google (accounts.google.com)
  B->>X: GET /signin
  X->>N: proxied
  N-->>B: editor page + our script (adds "Sign in with Google")
  B->>N: GET /rest/shekel-sso/login
  N-->>B: 302 to Google (state, nonce, PKCE; hd=shekel.africa)
  B->>G: sign in (Google enforces 2-Step Verification)
  G-->>B: 302 /rest/shekel-sso/callback?code&state
  B->>N: callback
  N->>G: code + PKCE verifier (back channel)
  G-->>N: ID token
  N->>N: check token, then check the user (see "Who gets in")
  N-->>B: Set-Cookie n8n-auth (HooksService.issueCookie), 302 /
```

**What ships.** A small npm package, outside the pnpm workspace, under `shekel/n8n-google-sso/` in this fork. It
holds:

- `hooks.js`, which `EXTERNAL_HOOK_FILES` points at;
- `login-button.js`, served by the hook and listed in `EXTERNAL_FRONTEND_HOOKS_URLS`;
- one dependency, `openid-client`, for discovery, the code flow with PKCE, and ID-token checks.

The package installs next to any n8n of a supported version. No n8n source file changes.

**Routes** (all under `/rest/shekel-sso/`, which n8n doesn't use):

- `GET /login` makes `state`, `nonce` and a PKCE verifier and stores them in a short-lived, signed, `HttpOnly`,
  `SameSite=Lax` cookie. It then redirects to Google with `scope=openid email profile` and `hd=shekel.africa`.
- `GET /callback` exchanges the code, checks the token, decides who gets in, issues the session and redirects to
  `/`. On any failure it redirects to `/signin?sso_error=<code>`. It never returns a stack trace or token contents.
- `GET /login-button.js` returns the static script that adds the "Sign in with Google" button to `/signin`. It hides
  nothing. The email and password form stays for the owner.

**Token checks.** `openid-client` checks the issuer, audience, expiry and nonce. Our code then requires:

- `email_verified === true`;
- `hd === "shekel.africa"`;
- an email in an allowed domain.

The `hd` request parameter alone is only a UI hint. The `hd` claim is what we enforce.

**Who gets in**, checked in this order. A refusal is logged without the email address.

1. **Invited or existing user.** We look up a `user` row with a case-insensitive email match, using the non-`.ee`
   `UserRepository` from `@n8n/db`. The user must not be `disabled` and must be `kind = 'person'`.
2. **Allow-list (off by default).** `SHEKEL_SSO_ALLOW_EMAILS` and `SHEKEL_SSO_ALLOW_DOMAINS`. A match with no user row
   creates a member shell through `HooksService.inviteUsers` (`hooks.service.ts:56`). Its inviter is the owner row, and
   its role is fixed to `global:member` in code. Members need no license.
   This is **not** the same path as the owner's invite. It calls `UserService.inviteUsers`, so it skips three things:
   the checks of `UserService.inviteUser`, the `user.invited` hook, and the email if SMTP is ever set up. That's
   acceptable for a member shell, and it's why the plugin never takes a role from input.
3. **Group allow-list (off by default).** `SHEKEL_SSO_ALLOW_GROUPS` is a comma-separated list of Google Group
   addresses, for example `n8n-users@shekel.africa`. We check membership of each listed group with the Admin SDK
   Directory API `members.hasMember(groupKey, memberKey)`. The check counts direct and nested membership in the same
   domain ([reference](https://developers.google.com/workspace/admin/directory/reference/rest/v1/members/hasMember)).
   A member with no user row is created as a member shell, the same way as in step 2.
4. Anyone else is refused with `sso_error=not_invited`. Being in `shekel.africa` alone does not let you in unless
   the domain allow-list is on.

**Group check details.**

- **Why there is a lookup at all.** Google ID tokens carry no `groups` claim, so the plugin must ask Google.
- **Credential.** We use a Google Cloud service account with **no domain-wide delegation**. In the Admin console it
  gets only the prebuilt read-only **Groups Reader** admin role. Since 2020, a service account with an admin role can
  call the Groups APIs as itself
  ([Workspace Updates, 2020-08](https://workspaceupdates.googleblog.com/2020/08/use-service-accounts-google-groups-without-domain-wide-delegation.html),
  [Cloud Identity setup](https://cloud.google.com/identity/docs/how-to/setup),
  [admin roles](https://support.google.com/a/answer/9807615)). The OAuth scope is
  `admin.directory.group.member.readonly`. If the key leaks, it can read group memberships and do nothing else. It
  cannot act as a user, unlike a key with domain-wide delegation.
  - **To verify before building:** Google's docs show this for the Group Administrator role. That `hasMember` works
    with only Groups Reader is an assumption. The builder must try it once on the real tenant before writing code.
    If Groups Reader is not enough, fall back to Group Administrator. It can change groups, so record that we
    accepted the risk.
- **Not used: `checkTransitiveMembership`** (Cloud Identity). It needs Workspace Enterprise or Cloud Identity
  Premium ([docs](https://cloud.google.com/identity/docs/how-to/query-memberships)). Shekel is on Business Standard
  (per the CTO, 2026-11-27), so it is not available. `hasMember` is part of the Admin SDK on every Workspace edition,
  and it is enough within one domain. Business Standard has prebuilt admin roles such as Groups Reader, but check
  that once in the Admin console.
- **Fail closed.** If the Directory call fails or times out (3 s), the group step refuses with
  `sso_error=group_check_failed`. Steps 1 and 2 still let in invited and allow-listed users, so a Google outage does
  not lock out staff who were invited by name.
- **Removal from a group.**
  - Users created through a group are recorded in n8n's `settings` table, key `shekel-sso.provisionedByGroup.<userId>`,
    through the non-`.ee` `SettingsRepository`.
  - At each SSO sign-in, those users must still be in a listed group, even though they now have a user row.
    Otherwise they are refused.
  - Users invited by name are not affected.
  - An open session ends within 12 h (needs `N8N_USER_MANAGEMENT_JWT_REFRESH_TIMEOUT_HOURS=-1`, see A1). n8n has
    no unlicensed way to set `disabled` (A2), so access cannot be cut at once through n8n's own switch; delete the
    n8n user instead.
- **A group address cannot sign in itself.** A Google Group is a mailing list, not an account. Only its member
  accounts sign in. A shared mailbox that is a real account (a user, not a group) is just another email on the
  email allow-list, and we advise against it, because it hides who did what.
- **Config:** `SHEKEL_SSO_ALLOW_GROUPS`, and `SHEKEL_SSO_GROUPS_SA_KEY_FILE` (the service-account JSON, mode 0400, owned
  by the n8n user, from the secret store).

**Pending invitees** (invited, not yet accepted, so no password yet). n8n has no free *service* that accepts an
invite. `processInvitationAcceptance` is a private method of `InvitationController`
(`packages/cli/src/controllers/invitation.controller.ts:47`). So on the first SSO sign-in our code finishes the user
row itself, through `PersonRepository` from `@n8n/db`:

- it sets the first and last name from the `given_name` and `family_name` claims;
- it sets a random 32-byte password that nobody knows, hashed with n8n's own `PasswordUtility`.

The user is then active and is not "pending" in the UI. **Trade-off (our call):** this skips n8n's
`user-signed-up` event and the `user.profile.update` and `user.password.update` hooks. We use none of those today.
This step changes plain user fields. It does not touch any license-gated data.

**Session.** We issue the normal `n8n-auth` cookie with the public, non-`.ee` `AuthService.issueCookie(res, user,
usedMfa = false)` (`auth.service.ts:311`). We don't use `HooksService.issueCookie`, because it passes
`person.mfaEnabled` as `usedMfa`. Its own comment calls that a possible security problem (`hooks.service.ts:63-67`).
With it, a Google sign-in would count as passing the n8n MFA of a user who turned MFA on.

- **Users with n8n MFA on are refused by SSO** (`sso_error=use_password_mfa`). They sign in with password + MFA.
  n8n's MFA is opt-in, and enforcing it is licensed (`mfa.service.ts:62`), so this affects only users who chose it.
- `GET /rest/login` accepts such a cookie (`auth.controller.ts:197`, `allowSkipMFA`).
- The cookie has no `browserId`, so n8n skips the browser-binding check (`auth.service.ts:445-447`). This is a small
  loss compared with a password login. We accept it on a VPN-only host.
- Set `N8N_USER_MANAGEMENT_JWT_DURATION_HOURS=12` and `N8N_USER_MANAGEMENT_JWT_REFRESH_TIMEOUT_HOURS=-1`. Without
  the second, n8n renews an active session before it expires, so a session has no upper limit (A1).
- Sign-out uses n8n's normal `/rest/logout`.

**Break-glass.** The owner keeps a local password, and n8n MFA if turned on, at `/signin`. If the owner has n8n MFA,
they always sign in that way. SSO never changes the owner's password or role, and the plugin never creates or
promotes an owner or admin.

**How the hook reaches n8n's services.** It loads `@n8n/di`, `@n8n/db` and `n8n/dist/services/hooks.service.js` from
the **running n8n's** install, using `require.main.require`, so that it gets the same DI container. A second copy of
`@n8n/di` would be a second, empty container. At start-up the hook checks that every symbol it needs exists. If one
is missing, it logs one clear error and registers no routes. n8n then still runs with password sign-in. The hook
never stops n8n from starting.

**Config** (env, read once at start):

- `SHEKEL_SSO_ISSUER`, default `https://accounts.google.com`;
- `SHEKEL_SSO_CLIENT_ID` and `SHEKEL_SSO_CLIENT_SECRET` (from the secret store, as other services);
- `SHEKEL_SSO_REDIRECT_URL=https://n8n.shekel.africa/rest/shekel-sso/callback`;
- `SHEKEL_SSO_HOSTED_DOMAIN=shekel.africa`;
- `SHEKEL_SSO_ALLOW_EMAILS`, `SHEKEL_SSO_ALLOW_DOMAINS` and `SHEKEL_SSO_ALLOW_GROUPS` (all empty). They only fill
  the first value of the stored allow-lists. After that the settings page is where you change them (see below);
- `SHEKEL_SSO_GROUPS_SA_KEY_FILE` (only when groups are used);
- `SHEKEL_SSO_STATE_SECRET`.

The Google OAuth client is of type "Web application", internal to the Workspace, with exactly that one redirect URI.

### SSO only: no passwords for anyone except the owner (decided 2026-11-28)

The aim is that staff sign in only with Google, and the owner's password stays as the emergency way in. n8n's own
"SSO only" switch comes with its Enterprise SSO modules, so we don't use it. A hook cannot run before
`POST /rest/login`. So we enforce this in three layers, and none of them changes n8n's code:

1. **nginx on `n8n.shekel.africa` returns 403** for every route that signs in with a password or sets one. The
   source for each route is given.
   - `POST /rest/login` (`auth.controller.ts:61`);
   - `POST /rest/forgot-password`, `GET /rest/resolve-password-token` and `POST /rest/change-password`
     (`password-reset.controller.ts:63,176,202`). These also cover the reset link the owner can make with
     `GET /rest/users/:id/password-reset-link`;
   - `POST /rest/invitations/accept` (`invitation.controller.ts:118`);
   - `PATCH /rest/me/password` (`me.controller.ts:130`);
   - `POST /rest/api-keys` and `POST /rest/api-keys/:id/rotate` (`api-keys.controller.ts:42,114`). Members hold
     `apiKey:create`. A personal API key would give public-API access without SSO, so we block creating keys.
     The owner creates keys through the emergency path below.
   - Also blocked (A3): the email-change routes (`GET /rest/resolve-change-email-token`,
     `POST /rest/confirm-email-change`), because SSO matches people by email, and the MCP server API key routes
     (`GET /rest/mcp/api-key`, `POST /rest/mcp/api-key/rotate`), because that key works without SSO.
   - **The rules must be case-insensitive regex locations that also match trailing slashes** (A3). n8n's routers
     ignore case and a trailing slash, so `location =` rules are bypassed by `POST /rest/LOGIN/`. The plugin repo
     ships the snippet as `deploy/nginx-sso-only.conf`.

   `GET /rest/login`, which asks "who am I", stays open. So do the plugin's own routes. The public `igbese` host
   already blocks all of these under ADR 0058.
2. **SSO users never know a password.** The plugin finishes invites itself and sets a random password (see
   "Pending invitees"). So nobody needs the invite link.
3. **The owner's emergency access goes around nginx.** n8n listens on `127.0.0.1:5678` (ADR 0058). The owner opens
   an SSM port-forward to that port on `Processor` and signs in there with password + MFA. This needs AWS access to
   the host, and CloudTrail records it. Over the VPN, nobody can use a password, the owner included.

Keep in mind:

- Sessions that are already open still last until they expire (12 h, with refresh off, A1) or the user is deleted.
- If n8n adds a new route that sets a password, nginx will not know about it. The contract test lists every
  `skipAuth` route and every route that changes a password, and it fails on any route that is not on the known list.
- The nginx rules belong to the Ops thread, in `ansible/n8n-host`.

### Settings page for allowed groups (decided 2026-11-28)

The owner manages the allow-lists in a page, not in env vars.

- **Where it is.** `GET /rest/shekel-sso/settings` serves one static HTML page with plain JavaScript and no build
  step. It uses n8n's CSS variables, so it looks native. The frontend hook script also adds a "Google sign-in"
  link to the user menu when the signed-in user is the owner. If that link breaks after an upgrade, the URL still
  works.
- **Who may use it.** Only the global owner. Every route goes through `HooksService.authMiddleware`
  (`hooks.service.ts:122`), then a check that `role.slug === 'global:owner'`. Anyone else gets 403.
- **The API.**
  - `GET /rest/shekel-sso/settings/config` returns `{ groups[], emails[], domains[], updatedAt, updatedBy }`.
  - `PUT /rest/shekel-sso/settings/config` changes them. It requires `Content-Type: application/json`, a custom
    header `X-Shekel-SSO: 1`, and an `Origin` equal to `N8N_EDITOR_BASE_URL`. These stop cross-site writes.
- **Checks on save.**
  - Each group must be an address in `shekel.africa`.
  - Each group is looked up with the Directory API `groups.get`, so a typo is caught at once. The Groups Reader
    role covers this lookup.
  - A group that doesn't exist is refused with a clear message.
  - There are at most 50 entries per list.
- **Storage.** n8n's `settings` table, key `shekel-sso.config`, as JSON, through the non-`.ee` `SettingsRepository`.
  The plugin keeps a copy in memory and reloads it after each save. n8n runs as one process, so no cross-process
  sync is needed.
- **What a change does.** It takes effect at the next sign-in. Removing a group does not end open sessions. The page
  says so and links to the Users page to disable someone.
- **Audit.** Each change is logged with the owner's user id, the time and the entries added or removed. Group
  addresses are not personal data.
- **Emails and domains.** The page also edits `emails` and `domains`, with the same checks. A domain must be
  `shekel.africa` or a subdomain of it, so no outside domain can be added by mistake.

### Part B: Sharing. Use n8n's free handover, and buy the license if real co-editing is needed

**Decision for now:** we do **not** build our own sharing. Staff get workflows by **handover**, which is free and
not license-gated:

- The owner (global owner role) can see and edit every workflow, so the owner never loses access.
- To give a workflow to a member, the owner calls n8n's **documented public API**:
  `PUT /api/v1/workflows/:id/transfer` with `{ "destinationProjectId": "<member's personal project>" }`, using an
  owner API key. `scripts/handover.sh <workflowId> <destinationProjectId>` in the plugin repo wraps that call. It takes the project
  ID, not an email, because the public API cannot list projects without a licence (A4); the settings page shows the
  personal project ID for an email. The backend needs only
  `workflow:move` on the source and `workflow:create` on the destination, which the owner has globally
  (`workflows.controller.ts:665-666`, `workflows.public.controller.ts:561`).
- The editor **hides** "Change owner" and the project picker unless team projects are licensed
  (`ActionsDropdownMenu.vue:247`, `MoveToFolderModal.vue:506`). **We do not un-hide them.** Bringing back a UI
  element that n8n hides behind a license would work against rule 4, even though the endpoint behind it is free. A
  script against the public API is a supported, ungated way in.
- After the move, the member sees the workflow, edits it, runs it and owns it. The owner still sees it.
- **Credentials:** a moved workflow still points at the owner's credentials, which the member's project cannot use.
  The transfer also deactivates the workflow and tries to activate it again as the mover
  (`workflow.service.ee.ts:872-891`). So the default is that the member makes their own credentials and rewires the
  nodes. Moving the credentials with the workflow is open point O3. **Do not hand over active production workflows**
  (for example the two public webhook workflows in Ops ADR 0058) until O3 is settled.

For two staff accounts, this covers "invited members can see and edit the workflows they're given". What it does
not give is two **members** editing the same workflow. A workflow lives in one personal project at a time.

**If we need several members on one workflow:** we buy n8n's licence tier that includes sharing (`feat:sharing`)
and turn it on. Its pricing must be checked when we need it. Nothing in Part A conflicts with that later.

**Rejected: our own "share" endpoint that writes `shared_workflow` editor rows.** It would technically work. The read
path honours such rows with no license check, and needs no core change. But:

1. It produces exactly what `@Licensed('feat:sharing')` exists to prevent. That breaks rule 4, and so in effect
   rule 1.
2. Unlicensed, n8n skips the save-time credential check. A member who is given one workflow could pick any of the
   owner's personal credentials, put one into an HTTP node and send the secret out. Closing that hole would mean
   writing our own access control around n8n's credential layer.
3. A fully independent access layer would mean replacing `permissions.ee/check-access.ts`, which every request
   runs through. That is a large fork of core, which this ADR is meant to avoid.

### Options considered

| | Option | Verdict |
|---|---|---|
| SSO 1 | **External-hook plugin with in-process OIDC** (above) | **Chosen.** No core change, one package, and it installs into any recent n8n. Its weak point is that it depends on `HooksService` and on n8n's module layout. A contract test covers that (see Tests). |
| SSO 2 | oauth2-proxy (or nginx `auth_request`) in front, plus a hook that trusts an `X-Auth-Email` header and issues the cookie | Rejected. It needs two moving parts and an extra daemon on `Processor`. It also opens a header-trust boundary: every nginx `location`, including the public webhook host, must strip the header, and one missed location means anyone can sign in as anyone. Its only gain is that we would not write OIDC code, and `openid-client` already does that. |
| SSO 3 | Add an OIDC module to core in the fork | Rejected. It is a merge conflict on every upstream release, and it would sit right next to the `.ee` OIDC module, so it would be hard to show that we wrote it independently. |
| SSO 4 | Community node package | Impossible. Nodes run only inside workflow executions and cannot reach Express, the login flow or the session. |
| SSO 5 | Turn on n8n's OIDC (`feat:oidc`) | Needs the Enterprise license. That is the clean route if we buy one for sharing anyway. |
| Share 1 | **Handover through the public-API transfer, plus the owner sees everything** | **Chosen** for now. |
| Share 2 | License for `feat:sharing` | Chosen **when** members need to co-edit. |
| Share 3 | Our own share rows | Rejected (above). |
| Share 4 | A shared "team" n8n login | Rejected. It defeats per-person SSO and the audit trail. |

## Threat model

Assets: the n8n session (it can run arbitrary code through Code nodes), and the stored credentials (production
secrets).

| Threat | Mitigation |
|---|---|
| Someone off the tailnet reaches the sign-in or callback | ADR 0058: `n8n.shekel.africa` resolves only on the tailnet, nginx allows only `100.64.0.0/10`, and the public host forwards only two exact `POST /webhook/...` paths. The plugin does not rely on this, but it is the outer wall. |
| A Google account outside the company (personal Gmail, another Workspace) | We require the `hd` claim and `email_verified`, and we require an invited user or an allow-list match. The `hd` request parameter is not trusted on its own. |
| A company account that was never invited | Refused unless the domain allow-list is on. The default is off. |
| CSRF or a code swapped in at the callback | `state` and PKCE are bound to a signed short-lived cookie, and the nonce is checked in the ID token. |
| A forged or replayed ID token | `openid-client` checks the signature against Google's JWKS, plus the issuer, audience and expiry. The token is fetched over TLS on the back channel and never taken from the browser. |
| A user is removed from Google but still holds a session | The session lasts at most 12 h, with refresh off (A1). n8n's `disabled` flag cannot be set without a licence (A2), so off-boarding deletes the n8n user (transferring their workflows), which ends the session at once. This goes in the off-boarding runbook. |
| An SSO user gets a local password through "forgot password" | Reset mail needs n8n's SMTP settings (`N8N_SMTP_*`). We have not checked whether `Processor` sets them. That is open point O2. |
| The groups service-account key leaks | It has no domain-wide delegation and only the read-only Groups Reader role, so it can read group memberships and nothing else. The file is 0400 and owned by the n8n user. Rotate it yearly. |
| Someone is removed from the group but keeps access | Users created through a group are checked against the group at every sign-in. Open sessions last at most 12 h, with refresh off (A1). Deleting the user ends one at once. |
| A Groups API outage | The group step fails closed. Users invited by name still get in. |
| Privilege escalation through the plugin | The plugin only finds members, or creates them when the allow-list is on. It never sets roles, and the owner and admin cannot be created through SSO. |
| An n8n upgrade changes `HooksService` or the module paths | The start-up self-check turns this into "SSO off, passwords still work", and the contract test catches it before deploy. |
| Hook code is a supply-chain path into the n8n process | One runtime dependency (`openid-client`), with a pinned version and lockfile. It is installed from our own tarball, not with `npm i` on the host. |
| Someone other than the owner changes the allow-lists | Every settings route checks the owner role after n8n's own auth. Writes need JSON, a custom header and a matching `Origin`. |
| A password still works, through an old route or a new one added in an upgrade | nginx blocks every route that signs in with a password or sets one. The contract test fails on any route it does not know. Emergency password access is only through SSM to `127.0.0.1`. |
| Secrets in logs | The plugin never logs tokens, codes or emails. Refusals log the reason code only. |
| Members and credentials (Part B) | Handover moves ownership. It does not make a shared editor, so the unlicensed credential-picker weakness is not exposed. |

## Upgrade path for new n8n releases

1. Merge the release tag into `fork-main` as `FORK.md` describes. That merge touches no code of ours, because
   Part A changes no core file.
2. CI runs the plugin **contract test** against the n8n version from npm that we are about to deploy (see below).
   If it is green, ship the same plugin version. If it is red, fix the plugin first. The fixes usually live in the
   one file that resolves n8n's internals.
3. Watch these surfaces in `git diff <old-tag> <new-tag>`:
   - `packages/cli/src/services/hooks.service.ts`;
   - `packages/cli/src/external-hooks.ts` and `abstract-server.ts`, for the `n8n.ready` arguments and order;
   - `packages/cli/src/auth/auth.service.ts`;
   - `packages/cli/src/services/user.service.ts`;
   - `EXTERNAL_FRONTEND_HOOKS_URLS` handling in `commands/start.ts`;
   - `packages/cli/BREAKING-CHANGES.md`.
4. Production must first move from 2.39.10 to the 2.49 line. See [`../upgrade-2.39-to-2.49.md`](../upgrade-2.39-to-2.49.md).
   That work is done in the Ops thread.

## Tests

- **Unit (Vitest, inside the plugin):**
  - token checks: a wrong `hd`, a missing `hd`, `email_verified=false`, a wrong audience, an expired token and a
    bad nonce must each be refused;
  - who gets in: an invited member, a pending invitee, a disabled user, a service account, an unknown address
    with the allow-list on and with it off, and a mixed-case email;
  - groups (Directory API stubbed): a member of a listed group with no user row is created; a non-member is
    refused; an API error or timeout refuses only the group step; a group-created user who has left the group is
    refused; a user invited by name who is not in any group still gets in;
  - state cookie: tampered, expired, or missing.
- **Contract (CI, runs for each n8n version we deploy):**
  - Start a real n8n from npm with SQLite in a temp `N8N_USER_FOLDER`, with the hook loaded. The OIDC issuer is a
    local mock provider (`oauth2-mock-server`).
  - Assert that `/rest/shekel-sso/login` redirects correctly.
  - Assert that the callback for an invited member sets `n8n-auth`, and that `GET /rest/login` with that cookie
    returns the member.
  - Assert that an uninvited address gets no cookie.
  - Assert that `/signin` loads the button script.
  - Assert that the owner's password login still works.
  - Assert that with a broken `HooksService` path, n8n still starts and password login works.
- **Settings page:**
  - a member and an anonymous caller get 403;
  - a write without the header, or from the wrong `Origin`, is refused;
  - a group that doesn't exist is refused;
  - a valid change takes effect at the next sign-in without a restart.
- **SSO only (contract):**
  - list the routes n8n registers with `skipAuth`, and every route that changes a password;
  - fail on any route that is not on the known list;
  - in a test nginx, assert that each blocked route returns 403 and that `GET /rest/login` still works.
- **Manual sign-off on the VPN host:** the owner and one colleague each sign in with Google. A personal Gmail is
  refused. The owner runs `handover.sh` for a non-production test workflow, and the colleague opens, edits and runs
  it after making their own credential.
- **Contract (also):** an unlicensed owner API key can call `PUT /api/v1/workflows/:id/transfer` into a member's
  personal project. API key scopes are a licensed feature (`feat:apiKeyScopes`), so check what scopes an
  unlicensed key gets. If the call fails, Part B falls back to option Share 2.

## Rollout (done by the Ops thread, not here)

1. Upgrade production to 2.49.x.
2. Create the Google OAuth client and store the secrets.
3. Install the plugin tarball. Set `EXTERNAL_HOOK_FILES`, `EXTERNAL_FRONTEND_HOOKS_URLS` and `SHEKEL_SSO_*`, plus
   `N8N_USER_MANAGEMENT_JWT_DURATION_HOURS=12` and `N8N_USER_MANAGEMENT_JWT_REFRESH_TIMEOUT_HOURS=-1`.
4. Restart `n8n.service`.
5. **Ops:** add the SSO-only nginx rules. Do this only after the first Google sign-in has worked, because the rules
   end password sign-in over the VPN.
6. **Ops:** check that the SSM port-forward to `127.0.0.1:5678` works for the owner.
7. If groups are used: create the service account, assign the Groups Reader role, store the key, and create the
   group (for example `n8n-users@shekel.africa`).
8. The owner invites the colleague, copies the link and does not need to send it. The colleague signs in with
   Google.

Rollback: remove the SSO-only nginx rules first, then unset `EXTERNAL_HOOK_FILES` and
`EXTERNAL_FRONTEND_HOOKS_URLS`, then restart.

## Open points

- **O1 (legal):** `LICENSE.md` says only the main branch is licensed, and release tags sit on release branches.
  Upstream's own npm and Docker builds come from those tags, so the practical risk looks low, but legal should
  confirm. Part A doesn't depend on this, because the plugin runs on the stock npm build.
- **O2 (decided 2026-11-28):** SSO only. nginx blocks every password route, and the owner's emergency access goes
  through SSM. With these routes blocked, whether SMTP is set up no longer matters for sign-in.
- **O3 (legal/CTO):** Moving a workflow with "share credentials" creates `credential:user` rows through n8n's own
  ungated transfer endpoint. We think that is fine, because it is n8n's own free feature used as shipped. If in
  doubt, members make their own credentials instead.
- **O5:** Is a handover enough for the colleague's work, or do two people need to edit the same workflow (which
  means Share 2, the license)?
- **O4 (decided 2026-11-27):** group sign-in is in v1 (CTO request). Still open: the group name(s), and whether
  Groups Reader is enough (see "Group check details").

## Amendments

Recorded on 2026-12-04, while building and testing the plugin (`shekelcoder/n8n-google-sso`) against n8n 2.49.7. They
correct facts. They do not change the decision.

- **A1, session length.** n8n renews an active session's cookie when it is close to expiry
  (`N8N_USER_MANAGEMENT_JWT_REFRESH_TIMEOUT_HOURS`). The "at most 12 h" statements hold only with that variable set to
  `-1`. Ops sets it with the other variables.
- **A2, `disabled`.** Only the licensed LDAP and SCIM features set a user's `disabled` flag. n8n's core has no
  unlicensed route or service for it, and the plugin does not write it, because that would add a licensed capability.
  To cut a person's access at once, delete their n8n user. For a group account (ADR 0002), the owner turns it off,
  which rotates its password.
- **A3, nginx.** n8n's Express routers ignore letter case and a trailing slash, so exact `location =` rules can be
  bypassed. The rules are `location ~* ^/rest/<path>/*$`, and no `location ^~ /rest/` may sit in the server block. The
  contract suite runs the snippet in a real nginx and sends changed spellings of each route. The email-change and MCP
  API key routes are blocked too (see "SSO only").
- **A4, handover.** The script takes a destination project ID. Listing projects through the public API is licensed
  (`feat:projectRole:admin`); the plugin's settings page looks up a personal project ID by email instead. An
  unlicensed owner API key can call the transfer endpoint; the contract suite proves it.
