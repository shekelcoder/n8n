# Shekel fork of n8n

This is Shekel's fork of [n8n-io/n8n](https://github.com/n8n-io/n8n), modified for internal use.
It is a modified copy of the software, as the Sustainable Use License requires us to state
(`LICENSE.md`, "Notices").

## Branch model

| Branch | What it is | Who writes to it |
|---|---|---|
| `master` | Mirror of `upstream/master`. Never commit here. | Fast-forward only, from upstream |
| `fork-main` | Our deployable line. It starts from an upstream **release tag** (first base: `n8n@2.49.7`) and carries our changes. | Our PRs, plus merges of new upstream release tags |
| `feat/*`, `fix/*` | Work branches cut from `fork-main` | Us; they merge into `fork-main` by PR |

Remotes: `origin` = `shekelcoder/n8n`, `upstream` = `n8n-io/n8n`.

`fork-main` is the **default branch** on GitHub (since 2026-11-28), so clones, PRs and the repo page start there.
`master` exists only to track upstream. To sync it, open the `master` branch on GitHub and use **Sync fork**, or
run `git push origin upstream/master:refs/heads/master`. Both only fast-forward. GitHub Actions are disabled on
this fork. Keep them disabled unless we add our own workflows, because upstream's 30 scheduled workflows would
then run from the default branch.

We base `fork-main` on release tags, not on `master`, because upstream `master` is a moving
pre-release line. Release tags (`n8n@X.Y.Z`) are what upstream publishes to npm and Docker.

Our changes live in separate folders where possible: `docs/shekel/` and `shekel/` (our own packages, kept outside the
pnpm workspace). Keep edits to upstream files small and list each one in
`docs/shekel/upstream-touchpoints.md`, so merges stay cheap.

## Pulling a new upstream release

```sh
cd /mnt/nas/code/shekel/n8n/fork-main
git fetch upstream --tags
gh api repos/n8n-io/n8n/releases/latest --jq .tag_name      # e.g. n8n@2.50.1

# keep master in sync (fast-forward only; stop if it refuses)
git push origin upstream/master:refs/heads/master

# merge the release into a branch, never straight into fork-main
git switch -c sync/n8n-2.50.1 fork-main
git merge --no-ff n8n@2.50.1 -m "Merge upstream release n8n@2.50.1"
# resolve conflicts, then:
#  - read packages/cli/BREAKING-CHANGES.md for the versions you skip
#  - list new DB migrations:  git diff --name-status <old-tag> <new-tag> -- packages/@n8n/db/src/migrations
#  - check engines.node in packages/cli/package.json
#  - run our tests (docs/shekel/ lists them)
git push origin sync/n8n-2.50.1     # then open a PR into fork-main
```

Never rebase `fork-main` and never force-push it. Upstream history stays intact so later merges work.

## Licensing rule (read before changing code)

n8n is under two licenses (`LICENSE.md`):

- Most of the code is under the **Sustainable Use License**. We may use and modify it "only for
  [our] own internal business purposes". We may not sell it or offer it as a service to others. We must keep
  all license and copyright notices. Modified copies must say they are modified (this file does that).
- Any file with `.ee.` in its name, or in a folder whose name contains `.ee` (for example
  `packages/cli/src/sso.ee/`, `.../ee/`), is under the **n8n Enterprise License** (`LICENSE_EE.md`).
  We may use it in production only with a valid Enterprise license. We may change it for development
  and testing, but n8n owns those changes and they also need a license to use.

So, in this fork:

1. **Never** remove, bypass, stub or patch a license check (`License`, `@Licensed`, `isLicensed`,
   `feat:*` flags, `LICENSE_FEATURES`, the license SDK), and never point n8n at a fake license server.
2. **Never** copy, port or adapt code from `.ee` files or folders into our code. Read them only to
   learn where a gate is, not how the feature works.
3. Our features are our **own independent implementation**, written in files without `.ee`, for
   internal Shekel use only.
4. Don't distribute builds of this fork outside Shekel.

`LICENSE.md` also says that "Content of branches other than the main branch (i.e. "master") are
not licensed". Release tags sit on release branches. Upstream publishes npm and Docker builds from
those same tags. Legal should confirm that building from a release tag is acceptable for internal use
(see `docs/shekel/`).
