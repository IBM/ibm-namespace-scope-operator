---
name: nss-bump-version
description: Use when the user wants to bump, increment, or release a new version of ibm-namespace-scope-operator (NSS) for a CPFS release (e.g. "bump NSS to 4.3.11 for CPFS 4.19.6", "learn from PR #451 and bump the version", "prepare a version bump PR"). Updates all 8 version-bearing files, commits with sign-off, pushes to the fork, and opens a PR against IBM/ibm-namespace-scope-operator. Base branch and old version can be specified.
metadata:
  argument-hint: "[new-version] [base-branch (default upstream/master)] [old-version (default: read from base branch)]"
---

# Bump ibm-namespace-scope-operator version

Repeatable workflow for the "Bump NSS version to X.Y.Z for CPFS A.B.C" PRs (reference: PR #451, 4.3.9 -> 4.3.10 for CPFS 4.19.5; PR #453, 4.3.10 -> 4.3.11 for CPFS 4.19.6).

Inputs (take them from the `/nss-bump-version` arguments or the user's request; use `ask_followup_question` for anything missing or ambiguous):

| Input | Default | Notes |
|-------|---------|-------|
| `NEW_VERSION` | none, required | e.g. `4.3.11` |
| `CPFS_RELEASE` | none, required | e.g. `4.19.6`. Used in the commit/PR title. Do not guess it. |
| `BASE_BRANCH` | `upstream/master` | Any `<remote>/<branch>`, e.g. `upstream/release-4.3`. |
| `OLD_VERSION` | read from `BASE_BRANCH` | Only override if the user states it. |

## Step 1 - Discover and confirm versions

1. `git fetch upstream` (or the remote part of `BASE_BRANCH`). Confirm the branch exists: `git rev-parse --verify <BASE_BRANCH>`.
2. Read the old version from the base branch, not from the current checkout. The local branch is often stale (in the PR #453 run, the checkout was at 4.3.8 while upstream was already at 4.3.10):
   ```bash
   git show <BASE_BRANCH>:version/version.go | grep Version
   ```
3. Cross-check with `git show <BASE_BRANCH>:helm/Chart.yaml | grep -E '^(version|appVersion)'`. If they disagree, or the user-supplied `OLD_VERSION` is not what the base branch contains, stop and ask which to use.
4. Check the remotes (`git remote -v`): `upstream` should be `IBM/ibm-namespace-scope-operator` and `origin` the user's fork. Note the fork owner for `--head`.
5. Confirm `NEW_VERSION` and `CPFS_RELEASE` with the user if not stated.

## Step 2 - Create a branch off the base branch

Always branch from the fetched base branch so the PR contains only the bump commit, regardless of what the current checkout holds.

```bash
git stash            # only if the working tree has changes
git checkout -b bump/nss-version-<NEW_VERSION> <BASE_BRANCH>
```

If that branch name already exists locally or on the remote, ask the user for a different name instead of overwriting. `git checkout -b` from a remote branch sets the upstream to `<BASE_BRANCH>`; Step 5 uses `git push -u origin` to retarget it to the fork.

## Step 3 - Replace the version strings

Files that contain the version (verified from PR #451):

| File | What changes |
|------|-------------|
| `version/version.go` | `Version = "OLD"` |
| `config/manager/kustomization.yaml` | `newTag: OLD` |
| `config/manager/manager.yaml` | `image: ...ibm-namespace-scope-operator:OLD` |
| `config/manifests/bases/ibm-namespace-scope-operator.clusterserviceversion.yaml` | `containerImage`, `olm.skipRange` (`<OLD`), `relatedImages` (leave `version: 0.0.0` alone) |
| `bundle/manifests/ibm-namespace-scope-operator.clusterserviceversion.yaml` | `containerImage`, `olm.skipRange` (`<OLD`), CSV `name` (`...vOLD`), deployment `image`, `spec.version`, `relatedImages` |
| `helm/Chart.yaml` | `version`, `appVersion` |
| `helm-cluster-scoped/Chart.yaml` | `version`, `appVersion` |
| `helm/templates/01-operator-deployment.yaml` | `containerImage` annotation and container `image` |

Do not hand-edit each file. Use a repo-wide replace limited to tracked files and skipping `go.sum` and `vendor/`. Escape the dots and anchor the end so `4.3.1` cannot match inside `4.3.10`:

```bash
OLD_RE='4\.3\.10'        # OLD_VERSION with dots escaped
git ls-files | grep -vE '(^vendor/|go\.sum$)' | xargs grep -lE "${OLD_RE}([^0-9]|$)" \
  | xargs sed -i '' -E "s/${OLD_RE}([^0-9]|$)/<NEW_VERSION>\1/g"
```

(`sed -i ''` is the macOS form; on Linux use `sed -i`.)

### Verify

```bash
git diff --stat
git ls-files | grep -vE '(^vendor/|go\.sum$)' | xargs grep -nE "${OLD_RE}([^0-9]|$)"
```

- The grep must return nothing.
- `git diff --stat` should list exactly the 8 files above with equal additions and deletions (18/18 in PRs #451 and #453: bundle CSV 6, base CSV 3, `helm/Chart.yaml` 2, `helm-cluster-scoped/Chart.yaml` 2, `01-operator-deployment.yaml` 2, `manager.yaml` 1, `kustomization.yaml` 1, `version.go` 1).
- If a file is missing or an unexpected one appears, investigate before committing; the file list may have changed since PR #451. Do not touch `createdAt` in the bundle CSV (PR #451 left it alone).
- Optionally run `go build ./...` to confirm `version.go` still compiles.

## Step 4 - Commit with sign-off

```bash
git commit -s -am "Bump NSS version to <NEW_VERSION> for CPFS <CPFS_RELEASE>"
git log -1 --format='%an <%ae>%n%B'
```

The `Signed-off-by` line comes from `git config user.name` / `user.email`. The output must show it. If it is missing, fix with `git commit --amend --signoff --no-edit`.

## Step 5 - Push to the fork and open the PR

```bash
git push -u origin bump/nss-version-<NEW_VERSION>
gh pr create --repo IBM/ibm-namespace-scope-operator \
  --base <BASE_BRANCH_NAME> \
  --head <FORK_OWNER>:bump/nss-version-<NEW_VERSION> \
  --title "Bump NSS version to <NEW_VERSION> for CPFS <CPFS_RELEASE>" \
  --body "Bump ibm-namespace-scope-operator version from <OLD_VERSION> to <NEW_VERSION> for CPFS <CPFS_RELEASE> release, following the same file set as #451."
```

- `<BASE_BRANCH_NAME>` is `BASE_BRANCH` without the remote prefix (`upstream/master` -> `master`).
- `--head` must be `<fork-owner>:<branch>` because the PR comes from a fork; get the owner from `git remote get-url origin`.
- If the commit is amended after pushing, use `git push --force-with-lease origin bump/nss-version-<NEW_VERSION>`.
- Report the PR URL to the user.
