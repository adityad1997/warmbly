# Fork upstream sync

Operator notes for `adityad1997/warmbly`. This file is fork-only; it is not part of the customer docs site.

## What runs automatically

The **Sync upstream release** workflow (`.github/workflows/sync-upstream-release.yml`) every four hours (and on manual **Run workflow**):

1. Checks that the `SYNC_TOKEN` secret can push to this fork
2. Reads the latest stable (non-draft, non-prerelease) release from `warmbly/warmbly`
3. Skips if this fork already has that tag
4. Merges that upstream tag into `main` (keeping fork patches)
5. Runs the migration version check, `go vet ./...` and `go test ./...` on the merged code
6. On success: pushes `main` and the same `vX.Y.Z` tag together, so either both land or neither does
7. The tag push starts `release.yml`, which builds `ghcr.io/adityad1997/warmbly/*` and creates the GitHub Release

The checks catch code that does not compile or fails a test. They do not catch a fork feature that upstream changes made behave differently, so read the release notes before applying an update.

The VPS at `/var/www/warmbly` is pointed at that registry and `RELEASES_GITHUB_REPO=adityad1997/warmbly`. Apply a new release with the admin **Update Warmbly** dialog (image mode). Host cron auto-apply is not installed yet.

## The SYNC_TOKEN secret

A fine-grained personal access token, stored under Settings → Secrets and variables → Actions as `SYNC_TOKEN`:

- Repository access: only `adityad1997/warmbly`
- Permissions: **Contents** read and write, **Workflows** read and write

The built-in `GITHUB_TOKEN` is not enough. Its pushes do not start `release.yml`, and it may not push a merge that changes `.github/workflows/`.

When the token expires, the first step of every run fails and says so. Generate a new one and replace the secret. That step cannot see the **Workflows** permission: if it is missing, the push step is refused with a message about the `workflow` or `workflows` permission.

## When a sync fails

Nothing is pushed. The run summary names the conflicting files or points at the failed step. If Issues are enabled on the fork, the workflow also opens one titled `Upstream sync failed: vX.Y.Z`.

```bash
cd /path/to/warmbly   # this fork clone
git remote add upstream https://github.com/warmbly/warmbly.git   # once
git checkout main && git pull --ff-only origin main
# keeps upstream's tag under another name, so vX.Y.Z is free for ours
git fetch --no-tags upstream refs/tags/vX.Y.Z:refs/tags/upstream-vX.Y.Z
git merge upstream-vX.Y.Z -m "chore: merge upstream vX.Y.Z"
# resolve conflicts, keep fork-only patches, then: git add -A && git commit
git tag -a vX.Y.Z -m "vX.Y.Z"
git push --atomic origin main vX.Y.Z
```

Wait for **Release** to finish on GitHub, confirm packages for any new image names are still Public, then use **Update Warmbly** on the VPS (or set `WARMBLY_TAG` and `docker compose pull && up -d`).

## Manual sync without waiting for the schedule

Actions → **Sync upstream release** → **Run workflow**.

If the latest upstream tag already exists on the fork, the run checks the token and exits successfully with a skip message.
