# Upgrade notes: production n8n 2.39.10 → 2.49.7

Production today: n8n 2.39.10, global npm install via nvm on the Lightsail host `Processor`,
systemd `n8n.service`, SQLite at `/home/podservices/.n8n/database.sqlite` (about 3.2 GB).
Source of every fact below: `git diff n8n@2.39.10 n8n@2.49.7` in this repo.

## Node.js

No change. Both tags require `node >=24.0.0` (`packages/cli/package.json`, `engines`).
The root `package.json` raises `pnpm` from `>=11.25.0` to `>=12.4.2`. That only matters for
building from source, not for `npm install -g n8n`.

## Database migrations

The two tags are ten minor releases apart. Between them, upstream added **about 128 migrations**:
103 common, 20 SQLite-only, 4 Postgres-only and 1 DSL. Most of them create or change tables for new
features (agents, self-healing, promotions, skills hub, apps). They run automatically on the first
start, and SQLite runs them in one go. Those that touch large or shared tables:

| Migration | Effect on our SQLite DB |
|---|---|
| `common/1793362576724-AddExecutionEntityWorkflowIdIndex` | `CREATE INDEX` on `execution_entity(workflowId)`. This is a **full scan of the largest table**. Expect minutes on a 3.2 GB file, with the DB locked. |
| `common/1793553583760-AddResumeAttemptsToExecutionEntity` | `ALTER TABLE … ADD COLUMN` (raw SQL, deliberately no table rebuild). Cheap. |
| `common/1792742505679-AddKindToUserTable` | Adds `user.kind` (`person`/`service`) with raw SQL. Cheap. Reverting it deletes service accounts. |
| `common/1793280161358-CreateExecutionLedgerTable` | New table, references executions. Cheap. |
| `common/1788780616817-DropGitConnectionTables` | Drops the git-connection tables (an EE source-control feature). We don't use it. |

**Before upgrading:**

1. Prune executions first (`EXECUTIONS_DATA_PRUNE`, `EXECUTIONS_DATA_MAX_AGE`), then `VACUUM`
   a copy of the DB, to shrink the index build.
2. Stop `n8n.service` and copy `database.sqlite` (plus `-wal`/`-shm` if present) and the
   `.n8n/config` encryption key. Downgrading after migrations is not supported, so restoring
   this copy is the rollback.
3. Rehearse the upgrade on a copy of the production DB and time the first start.

## Breaking changes (`packages/cli/BREAKING-CHANGES.md`)

The file adds an "Unreleased" section in this range. None of it affects us today:

- **SAML** validation is stricter (Audience, Destination/Recipient, a signing certificate is
  required, and each assertion is accepted only once). This is EE; we don't use it.
- **n8n Packages / Promotions (preview)** changed their API and CLI field names. We don't use them.

Also skim the GitHub release notes for 2.40–2.49 for behaviour changes that are not marked
breaking. That has not been done here.

## Other notes

- 2.49.7 was released on 2026-11-26. Consider waiting for one patch release, or pin
  the version on purpose.
- The fork's SSO work (see `docs/shekel/`) will be built against 2.49.x. So upgrading production
  to the 2.49 line comes before any SSO rollout.
