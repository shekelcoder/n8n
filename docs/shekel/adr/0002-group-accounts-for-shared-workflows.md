# 0002: Group accounts. Members of a Google Group sign in as the group to share its workflows

- **Status:** Proposed
- **Date:** 2026-11-30
- **Deciders:** CTO. Legal confirms the licensing reading (see "Licensing").
- **Base:** `fork-main` at `n8n@2.49.7`
- **Builds on:** [ADR 0001](0001-google-sso-and-workflow-handover-without-ee.md) (Google sign-in plugin, SSO only,
  allowed-groups settings page, handover)

## Context

ADR 0001 gives each person their own n8n account through Google sign-in. Sharing between accounts works only by
handing a workflow over. We want something closer: **a Google Group owns workflows, and everyone in the group can
open and edit them.**

In n8n this is a **team project**. Team projects are licence-gated:

- `feat:projectRole:admin`;
- `quota:maxTeamProjects`, which is 0 without a licence;
- `@Licensed('feat:sharing')` on workflow sharing.

Three options were considered on 2026-11-28:

| Option | What | Verdict |
|---|---|---|
| G1 | Our code writes team-project and `project_relation` rows for each Google Group | **Rejected.** It produces exactly what the licence gate exists to stop (FORK.md rule 4), even without touching the check. |
| G2 | **Group accounts:** one ordinary n8n member account per group, which members sign in as | **Chosen** by the CTO on 2026-11-30 |
| G3 | Buy the licence (team projects plus sharing) | Kept as the upgrade path |

## Decision

The SSO plugin from ADR 0001 (`shekel/n8n-google-sso/`) gains **group accounts**. We change no n8n code.

### What a group account is

- It is an ordinary n8n user row: `kind = 'person'`, role `global:member`.
  - It is created through the same non-EE path as SSO-provisioned members (ADR 0001, Part A).
  - It has a random password nobody knows. Password sign-in is blocked by nginx anyway (ADR 0001, "SSO only").
  - Its email is the Google Group's address, for example `finance@shekel.africa`.
    - A Google Group cannot sign in to Google, so no person can match this row through the ADR 0001 "existing user" rule.
    - The plugin also refuses a direct Google sign-in whose verified email equals a group-account email. This is defence in depth.
  - Its first name is the group name. Its last name is `(group)`, so it is obvious in n8n's UI and history.
- The plugin keeps the group → account mapping in the `settings` table, key `shekel-sso.groupAccounts`:
  `{ [groupEmail]: { userId, enabled, createdAt, createdBy } }`. The key is read through `SettingsRepository`, as in
  the ADR 0001 settings page.
- The group's workflows and credentials live in the account's **personal project**, as for any member.
- The instance owner still sees everything, as today.
- n8n without a licence has no user limit (`quota:users` defaults to unlimited, `license.ts:495`), so extra
  accounts cost nothing.

### Managing group accounts (owner only)

This is an extension of the ADR 0001 settings page (`/rest/shekel-sso/settings`):

- Each allowed group has a **"Group account"** switch.
- Turning it on creates the account the first time. If the account already exists, turning it on re-enables it.
- Turning it off:
  - marks the account `enabled: false` in the mapping, so nobody can sign in as it;
  - **rotates its password** to a new random value. n8n's session hash comes from the email and the password hash
    (`auth.service.ts:588`), so this ends every live session of that account at its next request.
  - Its workflows stay, and active workflows keep running. The owner can hand them over with the ADR 0001 script.
- A group needs a group account only for shared work. Membership alone still lets someone sign in as themselves
  (ADR 0001 group allow-list).

### Signing in as the group

1. The person signs in with Google as in ADR 0001, which proves who they are.
2. The plugin asks Google (`members.hasMember`, ADR 0001) which of the **enabled** group accounts this person belongs to.
   - It fails closed: if Google errors or times out (3s), no group options are offered.
   - The person can still sign in as themselves.
3. If there are none, the plugin signs them in as themselves, exactly as ADR 0001 describes.
4. If there are some, it shows a server-rendered chooser page at `/rest/shekel-sso/choose`. The choices are
   "Continue as me" and one button per group.
   - The page is bound to a short-lived pending-choice cookie:
     - an HS256 token holding `{ personId, groups[], nonce }`;
     - signed with a key derived from `SHEKEL_SSO_STATE_SECRET` (as built; keeps the plugin out of n8n's key handling);
     - 2-minute expiry;
     - `HttpOnly`, `Secure`, `SameSite=Lax`, path `/rest/shekel-sso/`.
   - The choice is sent as a `POST` with the nonce. The plugin checks `Origin` as on the settings page.
5. On a group choice, the plugin **checks membership again**. It also checks that the account is still enabled.
   - It then issues the normal n8n cookie for the group account: `AuthService.issueCookie(res, groupUser, false)`.
   - The cookie gets the same 12-hour lifetime as any session (with refresh off; ADR 0001 amendment A1).
6. The plugin writes an audit entry (below) and redirects to the editor.

The plugin injects a frontend hook that adds a **"Switch account"** item to the user menu. It points to
`/rest/shekel-sso/login`, which runs steps 1–6 again. While someone is signed in as a group, a small banner shows
"Signed in as Finance (group) — you are &lt;person&gt;". The person's name comes from a plugin endpoint that reads
the audit entry for the session's group sign-in. The frontend hook is cosmetic. Access control is on the server.

### Audit log

n8n's own history (workflow versions, "last updated by", executions started by hand) records the **group account**,
not the person. The plugin keeps its own record of who acted as which group:

- **What is logged:** every group sign-in, sign-in attempts the plugin refused, group-account switches turned on or
  off, and password rotations.
- **Fields per entry:** time, person's Google email, n8n user id of the person, group email, group-account user id,
  outcome, client IP (from `X-Forwarded-For`, set by nginx), and a hash of the session's JWT.
  - The JWT hash lets an entry be matched to the session that made a change.
- **Where it is written:**
  - an append-only JSON-lines file at `$N8N_USER_FOLDER/shekel-sso/audit.log`, mode 0600;
  - n8n's logger, at `info` level, so it also reaches journald on the host.
  - The plugin does not add database tables, so it needs no migrations of its own (see "Upgrade path").
- **Viewing:** the owner sees the last 200 entries on the settings page. The file holds everything.
  Rotation is done by logrotate on the host (Ops).
- These are staff work emails, not customer data. Nothing about customers is logged.

So "who changed this workflow at 14:02" is answered in two steps:

1. n8n's history says the Finance group account changed it.
2. The audit log shows who was signed in as Finance at that time.

If two people were signed in as Finance at once, the log narrows it to those people. It does not settle it. We
accept that. See "Consequences".

### Moving workflows between a person and a group

This uses the ADR 0001 handover script (`shekel/scripts/handover.sh`, public API `PUT /api/v1/workflows/:id/transfer`)
with the owner's API key. The destination is the group account's personal project. We do not add a "Move" button in the
UI: n8n hides its own button without a licence, and ADR 0001 decided not to un-hide it. Credentials used by the
workflow follow ADR 0001 open point O3.

### Editing at the same time

Two people signed in as the same group account are, to n8n, one user in two browser tabs. n8n's editing lock is held per
client (`collaboration.service.ts:186`, `acquireWriteLock(workflowId, clientId, userId)`), so one person edits while
the other sees the workflow read-only. A test must confirm this (see "Tests"). If the test fails, the fallback is a
rule: one person edits a group workflow at a time. Saving an outdated version is still caught by n8n's version check.

## Licensing

This is the closest call in this fork, so it is written out:

- **What we use:**
  - ordinary member accounts, which have no user limit;
  - personal projects;
  - `AuthService.issueCookie`, the same non-EE call as ADR 0001;
  - our own Google check.
- **What we don't use:** any `.ee` file, licence flag, team-project row, sharing row or role that needs
  `feat:advancedPermissions`. No licence check is touched.
- **The argument that it is allowed:**
  - Any n8n install already lets people share one account by sharing its password.
  - Our code does the same thing, more safely: Google proves each person, membership is checked at every sign-in,
    and each use is logged.
  - The gated features are per-person roles and per-person history inside a shared project. We don't provide those.
- **The argument against:**
  - FORK.md rule 4 says not to use our code to produce the effect a licence gate exists to stop.
  - "Several people work on the same workflows" is part of what team projects sell.
- **Our position:**
  - This is an account-sharing feature, not a re-implementation of team projects.
  - It is still close enough that **legal must confirm it before rollout**, together with ADR 0001 O1.
  - If legal says no, we take G3 (licence). Group-account workflows move into team projects with the handover script.

## Threat model

| Threat | Control |
|---|---|
| Someone who has left the group keeps using the group account | Membership is checked at every group sign-in. The session lasts at most 12 hours, with refresh off (ADR 0001, A1). For immediate removal, the owner turns the group account off and on, which rotates its password and ends all its sessions. |
| A person forges the chooser `POST` to pick a group they are not in | The pending-choice token is signed and lists only the groups the plugin found. Membership is checked again on `POST`. The token expires after 2 minutes and is single-use (the nonce is kept in memory until expiry). |
| CSRF on the chooser | `SameSite=Lax` cookie, `POST` only, `Origin` check, nonce. |
| A Google outage stops group sign-in | Fails closed: no group options. People still sign in as themselves. |
| Password sign-in to the group account | The password is random and unknown, and nginx blocks password sign-in (ADR 0001). |
| Someone signs in with Google as the group address | Google Groups cannot sign in, and the plugin refuses an SSO email that equals a group-account email. |
| A group account has MFA turned on by a member | That would bind the account to one person's authenticator. The plugin refuses group sign-in for an account with `mfaEnabled` and logs it. The owner can reset MFA. |
| A member creates an API key for the group account | Blocked by the ADR 0001 nginx rule on `POST /rest/api-keys`. |
| A member changes the group account's email or name in n8n settings | The plugin matches on the mapped `userId`, not the email, and the email is not used for Google sign-in. The settings page shows a warning when the email no longer matches the group. |
| Credentials in the group account are visible to every member | Intended: the group's credentials are shared. n8n masks secret fields in the UI. Personal credentials stay in personal accounts. |
| The audit log is changed | The file is 0600 under the n8n user. A copy goes to journald. This is not tamper-proof, and we accept that for internal use. |
| Attribution is lost | n8n history shows the group, not the person. The audit log maps the time to a person, or to the few people signed in at that time. |

## Consequences

- **Good:**
  - Real group-owned workflows, today, with no licence.
  - Membership is driven by Google Groups.
  - One extra choice at sign-in.
- **Bad:**
  - n8n's own history names the group, not the person. The audit log fills the gap, but only by time.
  - All members are equal inside a group. There are no viewer or editor roles.
  - Moving work between "me" and a group needs the owner and a script.
  - People must switch accounts to see their own workflows and the group's. They cannot see both at once.
- **Effort:** about 3–4 days on top of ADR 0001. That covers the chooser, the account switches, the audit log, the
  banner and switch item, and tests.

## Upgrade path

Nothing new beyond ADR 0001: the plugin uses the same internal services (`AuthService`, `PersonRepository`,
`SettingsRepository`, `PasswordUtility`, `HooksService`) and the same `settings` table.

Two points are worth checking on each upstream release:

- `createJWTHash` still covers the password (`auth.service.ts:588`). The kill-sessions-on-disable step depends on
  it. A contract test asserts it.
- The collaboration lock is still per client.

## Tests

- **Unit:**
  - The chooser offers only enabled groups the person belongs to.
  - The token expires and is single-use.
  - Membership is checked again on `POST`.
  - A Google error offers no group options.
  - A group account with MFA is refused.
  - An SSO email equal to a group email is refused.
  - Disabling a group account rotates its password and writes an audit entry.
- **Contract** (runs against the n8n version in use):
  - Changing the password hash invalidates an issued cookie.
  - A group account is a normal `global:member` with a personal project.
  - No team-project or `shared_workflow` row is written by the plugin. The test diffs those tables before and after
    a full test run.
- **Collaboration:** two browser clients signed in as the same group account open the same workflow. Only one gets
  write access. The other's save is refused or read-only.
- **Manual:**
  - Sign in as yourself, then as a group. Make an edit. Check that n8n history shows the group and the audit log
    shows you.
  - Turn the group account off. Check that the open group session ends.

## Rollout

These steps come after ADR 0001 rollout step 8. The Ops thread does them on the host.

1. Legal confirms the licensing reading above.
2. The owner turns on the group account for one pilot group.
3. Hand over one non-production workflow to it and run the manual tests.
4. Add a logrotate rule for `shekel-sso/audit.log`.
5. Widen to other groups.

## Open points

- **O6:** legal confirmation of the licensing reading, with ADR 0001 O1.
- **O7:** which groups get a group account first (this needs the group names from ADR 0001 O4).
- **O8:** how long to keep the audit log. Proposed: 1 year.
