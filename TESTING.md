# vite-plus ecosystem-ci: testing rules and guidelines

This document gives the rules for smoke-testing [vite-plus](https://github.com/voidzero-dev/vite-plus) pre-releases against real-world apps. This org holds forks of real projects. To validate a release candidate, upgrade these forks to that candidate. Then confirm that each fork still installs, builds, and tests.

This document is the source of truth. The vite-plus `release-manager` skill links here and stays minimal. The catalog and the setup rules can therefore change here without a change to vite-plus.

## Mandatory rule: test PRs target the fork, never the upstream

**Open every test PR against the `vite-plus-ecosystem-ci` fork. Never open one against the original upstream repo.** This rule has no exceptions. A smoke-test PR is a vite-plus version bump. A bump opened against `vuejs/core`, `cloudflare/vinext`, or `varletjs/varlet` sends noise to real maintainers, and it can disclose a prerelease.

Two things make the wrong target easy to hit. `gh pr create` inside a fork **uses the parent (upstream) as its default base repo**. These clones also have a `source` remote that points to the upstream. Use these commands to prevent the mistake:

```bash
name=<name>; branch=<tracked-branch>          # from ecosystem.json
cd ~/git/github.com/vite-plus-ecosystem-ci/$name

gh repo set-default vite-plus-ecosystem-ci/$name        # pin gh's base repo to the fork

git switch -c test/bump-vp-<version> "$branch"          # test branch off the tracked branch
# ... apply the vite-plus bump, commit ...
git push -u origin test/bump-vp-<version>

# open the PR explicitly against the fork, base = the tracked branch:
gh pr create --repo vite-plus-ecosystem-ci/$name --base "$branch" \
  --head test/bump-vp-<version> --title "test: vite-plus <version>" --fill
```

Check the target before you submit the PR, and again after you submit it. The URL must contain `vite-plus-ecosystem-ci`. It must never contain the upstream owner:

```bash
gh pr view --repo vite-plus-ecosystem-ci/$name --json url --jq .url
```

`scripts/setup-local.sh` runs `gh repo set-default` on every clone that it sets up. `gh pr create` then uses the fork as its default.

## Catalog

[`ecosystem.json`](./ecosystem.json) is the machine-readable list of forks. Each entry has these fields:

| field | meaning |
| --- | --- |
| `name` | fork repo name under this org |
| `upstream` | original `owner/repo` the fork tracks |
| `branch` | the branch to test (**often NOT the fork default branch**) |
| `packageManager` | `pnpm` \| `npm` \| `yarn` \| `bun` \| `node` (no committed lockfile) \| `other` (non-JS) |
| `monorepo` | workspace / `packages` layout present |
| `notes` | free-form (e.g. "CI runs on push only") |

The set of forks changes over time, because maintainers add repos and remove repos. Use `ecosystem.json` as the authoritative list. Keep it in agreement with the actual org repos. `scripts/setup-local.sh` and `scripts/enable-actions.sh` read this file. "Maintaining the catalog" below gives a drift check.

## Why a plain `gh repo clone` is not enough

These forks have three properties that are easy to miss:

1. **The tracked branch is often not the default branch.** `gh repo clone` checks out the fork's default branch, which the fork inherits from upstream. For several repos that branch is the wrong branch to test. For example, `vue-core` tracks `minor`, `varlet` tracks `dev`, `Ivy-Framework` tracks `development`, `media-processors` tracks `develop`, and seven repos track `master`. Always check out the `branch` value from `ecosystem.json`.
2. **The fork name can differ from the upstream repo name.** Maintainers create forks with `--fork-name` to keep a stable, unambiguous name. For example, `vue-core` comes from `vuejs/core`, `react-hookz-web` comes from `react-hookz/web`, and `dotabod-backend` comes from `dotabod/backend`.
3. **You must enable GitHub Actions on the fork.** If Actions stays off, fork CI never runs. New forks start with Actions off. Scheduled workflows keep the `disabled_fork` state even after you turn on the repo-level setting, because that setting does not activate them.

## Verify locally

### 1. Get a local checkout on the right branch

Clone into one parent directory, so that one step can remove the whole test environment. Set two remotes: `origin` for the fork, and `source` for the upstream.

```bash
DEST=~/git/github.com/vite-plus-ecosystem-ci
name=<name>; branch=<branch>; upstream=<owner/repo>   # from ecosystem.json

git clone git@github.com:vite-plus-ecosystem-ci/$name.git "$DEST/$name"
git -C "$DEST/$name" checkout "$branch"                 # REQUIRED: land on the tracked branch
git -C "$DEST/$name" remote add source git@github.com:$upstream.git
```

The script does the same steps from the manifest, for one repo or for all of them:

```bash
scripts/setup-local.sh <name>     # one repo
scripts/setup-local.sh --all      # every repo in ecosystem.json
scripts/sync-forks.sh <name>      # safely sync one fork base with upstream
scripts/sync-forks.sh --all       # safely sync every fork base with upstream
# cleanup after a release:
rm -rf ~/git/github.com/vite-plus-ecosystem-ci
```

Run `scripts/sync-forks.sh --check --all` for a no-push drift report. The sync command fast-forwards a fork only when its tracked branch has no fork-only commits. It reports `MANUAL` and does not change a divergent fork. Exit code `2` means that at least one selected fork still needs a sync or manual work.

Run these scripts from an up-to-date `main` of this repository. An old feature-branch checkout can lack a script or carry a stale manifest.

**A `MANUAL` fork whose fork-only commit came from upstream.** Upstream sometimes rewrites history after a sync, so the fork keeps an upstream commit that upstream no longer has. Check that the commit is not one of our test fixes: look at its author and subject, and search this repository's history for it. If it carries no fork-specific change, ask the release manager before you reset the tracked branch to upstream:

```bash
git push --no-verify --force-with-lease="$branch:$(git rev-parse "origin/$branch")" origin "source/$branch:refs/heads/$branch"
```

### 2. Make sure Actions is enabled on the fork

```bash
scripts/enable-actions.sh <name>
```

These commands do the same work by hand:

```bash
name=<name>
gh api -X PUT repos/vite-plus-ecosystem-ci/$name/actions/permissions -F enabled=true -f allowed_actions=all
gh api repos/vite-plus-ecosystem-ci/$name/actions/workflows \
  --jq '.workflows[] | select(.state=="disabled_fork") | .id' \
| while read -r id; do
    gh api -X PUT repos/vite-plus-ecosystem-ci/$name/actions/workflows/$id/enable
  done
gh api repos/vite-plus-ecosystem-ci/$name/actions/workflows \
  --jq '[.workflows[]|select(.state!="active")]|length'   # want 0
```

### 3. Run the smoke test

Run the vite-plus harness against the local checkout. The `release-manager` skill gives the release-specific arguments.

```bash
# from a vite-plus checkout:
.github/scripts/test-pkg-pr-new-migrate.sh <PR#> ~/git/github.com/vite-plus-ecosystem-ci/<name> --no-interactive
```

Six local problems look like vite-plus failures and are not:

- **TLS inspection.** A corporate zero-trust client can re-sign `registry-bridge.viteplus.dev` with a root that the OS trusts but Node does not. Every bridge fetch then fails with `ERR_PNPM_META_FETCH_FAIL ... fetch failed`, while `curl` works. `node -e "fetch('https://registry-bridge.viteplus.dev/vite-plus')"` shows `SELF_SIGNED_CERT_IN_CHAIN`. Export that root certificate and set `NODE_EXTRA_CA_CERTS` for the harness and every control run.
- **Parallel runs.** Concurrent installs that share one pnpm store can stall at 0% CPU while one process holds the store's `index.db`. Rerun the stuck project alone before you call it a hang.
- **Bundled npm.** The final install in `vp migrate` uses the Node that the global CLI manages. On Node 22.18 that is npm 10.9, which fails on some `$name` overrides (`Unable to resolve reference $name`) that npm 11 and later resolve. The npm debug log names the npm version that ran.
- **The harness's environment lines.** The `vp --version` output that the harness prints describes the directory you launched it from, not the project.
- **Network stalls.** A transient SSH or registry failure fails a whole batch at once (`ssh: connect to host github.com port 22`, `Connection refused`, `could not resolve an immutable registry bridge commit`), and a stalled `git fetch` in the sync step can hang with no output. Retry transient failures, put a timeout on the sync step as well as on the migrate run, and rerun affected projects one at a time.
- **Stale pnpm metadata from an earlier sweep.** pnpm caches package metadata under the bridge registry, and an entry from an earlier sweep can be weeks old. The migrate install then fails with `ERR_PNPM_NO_MATCHING_VERSION` for a version that npm serves, and pnpm names an older "latest release". Delete the bridge-keyed metadata older than a day (on macOS: `find ~/Library/Caches/pnpm/v*/metadata* -path '*registry-bridge.viteplus.dev*' -type f -mtime +0 -delete`) and rerun the project.

**How to choose a target.** Select a fork whose stack matches the risk area of the release. Query `ecosystem.json`:

```bash
jq -r '.repos[] | select(.packageManager=="bun") | .name' ecosystem.json          # bun install-path changes
jq -r '.repos[] | select(.monorepo) | .name' ecosystem.json                       # catalog / workspace changes
jq -r '.repos[] | select(.packageManager=="other") | "\(.name) (\(.upstream))"' ecosystem.json  # native / non-JS
```

Select a fork whose pinned `vite-plus` version is the immediately previous release. Migrate then does a real upgrade instead of no work.

**A failed local migrate is a starting point, not a verdict.** When a full-catalog sweep drives this harness, it is tempting to gate the fork-PR step on a clean local run and skip whatever failed. Do not stop there. Most of these failures are one-line config problems in the project, not vite-plus problems: see "Supply-chain gates that reject the preview build" and "Forks pinning an old pnpm". Fix each one on the test branch, rerun the migrate, and open the PR. A skipped fork contributes nothing to the release signal, and the skip is invisible in a pass/fail tally.

## Smoke-test via a fork PR (CI)

A local `vp migrate` does not exercise the project's own CI. To do that, open a draft PR on the fork. The CI of that fork then runs against the prerelease. The mandatory rule above still applies: the PR targets the fork, never the upstream.

### 1. Sync from source, then branch

Always start the test branch from the latest upstream code. Do not start it from the fork branch, which can be stale. Run the safe sync command from the `.github` checkout. Then create the test branch from `source`:

```bash
name=<name>; branch=<tracked-branch>; version=<vite-plus-prerelease>   # branch from ecosystem.json; version = the build under test
scripts/sync-forks.sh "$name"
cd ~/git/github.com/vite-plus-ecosystem-ci/$name
git switch -c "update-vite-plus-prerelease-test-$version" "source/$branch"
```

**Fast-forward the fork's tracked branch to upstream first.** A branch off `source/$branch` is not sufficient. The PR uses the *fork's* branch as its base. If that base is stale, the PR contains every upstream commit since the last sync, and not only the upgrade. Sync the base before you open PRs. The script skips any fork whose branch has commits that the upstream does not have. It never force-pushes a tracked branch.

The script applies these checks before it pushes:

```bash
git fetch origin "$branch"
git fetch source "$branch"
git rev-list --left-right --count "origin/$branch...source/$branch"   # left = fork-only commits; must be 0 to sync
git push --no-verify origin "source/$branch:refs/heads/$branch"
```

GitHub does not calculate the merge base again when the base branch moves. After a sync, the script prints `REOPEN` and lists matching open smoke-test PRs when `gh` is available. Close and reopen the current release PR. Close old release PRs and delete their branches. A reopened draft stays a draft.

**Run `scripts/sync-forks.sh "$name"` immediately before you open each PR.** Do not check divergence only at the start of the run. A full-catalog sweep takes hours. An active upstream can add more than 80 commits in that time. A fork that you synced at the start can be stale when its PR runs. A PR on a stale base differs from the release under test in two ways at the same time. You cannot then assign a cause to a failure.

Branch name convention (required): **`update-vite-plus-prerelease-test-{version}`**. The `{version}` value is the vite-plus prerelease under test. It is a preview build `0.0.0-commit.<sha>`, or a tagged prerelease such as `0.2.3-alpha.1`.

Some projects apply their own branch-name policy in CI, and that policy can reject the required name. When a `Validate branch name` check fails, read the required pattern from the job log. Then rename the branch for that project only. The convention above still applies to every other project. For example, a conventional-commit pattern such as `^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)/[a-z0-9]+(-[a-z0-9]+)*$` rejects the dots in `0.0.0-commit.<sha>`. Remove the dotted version and keep only the sha:

```bash
git branch -f "test/vite-plus-prerelease-<sha>" "update-vite-plus-prerelease-test-$version"
git push --no-verify -f origin "test/vite-plus-prerelease-<sha>"
```

You cannot change the head branch of a PR after you create it. Close the original PR. Then open a new PR from the renamed branch. The rename also lets jobs run that the branch-name gate had skipped, and those jobs can then report failures of their own.

### 2. Apply the upgrade

Upgrade vite-plus on that branch. For example, run `vp migrate` from the preview build; see the release-manager skill or the local harness. Commit only the files that the upgrade changes. These are usually `package.json` and the bridge `.npmrc`. Force-add `.npmrc` if the project ignores it in `.gitignore`. Never commit `node_modules`. Projects that commit no lockfile do a fresh install in CI.

**Run the project's own format command before you commit.** Use its script, config, and scope (for example `vp fmt -c .oxfmtrc.json <paths>`), not a bare `vp fmt`: a bare run ignores a config passed with `-c` and formats files outside the paths the project checks, which produces hundreds of unrelated changes. A new oxfmt version formats files that the previous version did not format. Code that the upgrade did not touch can therefore fail a check. Projects whose CI runs `vp check` (or `vp fmt --check`) fail this way. Running the format command corrects those files first and adds them to the upgrade commit. Only genuine failures then remain in CI:

```bash
vp run format   # the project's format script, or vp fmt with its own config and paths
git add -A && git commit --amend --no-edit --no-verify
```

`vp migrate` installs Vite+ git hooks. The project's own pre-commit and pre-push checks then run against the test commit. Those checks can block the commit because of lint or type errors that are already in the project. Use `--no-verify` on both `git commit` and `git push` for these test commits. `--no-verify` does not skip a `prepare-commit-msg` hook, and some projects use one to rewrite the subject: gitmoji turns it into `🚨 test: upgrade vite-plus prerelease`. Tooling that finds the upgrade commit by its subject must allow such a prefix.

**Keep the commit subject short.** The obvious subject is `test: upgrade vite-plus to prerelease 0.0.0-commit.<40-char sha>`. It is more than 70 characters, so it fails commitlint's default `header-max-length` of 72 on every project that runs commitlint. That red check comes from the test commit itself, not from the project. Put the version in the commit body instead:

```bash
git commit --no-verify -m "test: upgrade vite-plus prerelease" \
  -m "vite-plus 0.0.0-commit.<sha>, via the ecosystem-ci smoke test."
```

### 3. Draft PR on the fork, assigned to the release manager

Open the PR **as a draft**. Use the tracked branch as the base. Open it under `vite-plus-ecosystem-ci`. **Assign it to the release manager**:

```bash
gh pr create --repo vite-plus-ecosystem-ci/$name --base "$branch" \
  --head "update-vite-plus-prerelease-test-$version" --draft \
  --assignee <release-manager> \
  --title "test: vite-plus prerelease $version" \
  --body "Ecosystem-ci smoke test. Draft / do not merge."

# confirm the PR is within the fork (never upstream):
gh pr view <PR#> --repo vite-plus-ecosystem-ci/$name --json isCrossRepository --jq '.isCrossRepository'   # must be false
```

Keep the PR description, PR comments, and test-branch commit messages free of references to vite-plus PRs or issues, such as `voidzero-dev/vite-plus#123` or their URLs. GitHub records each one as a "mentioned this" entry on the vite-plus timeline, so one sweep adds dozens of entries to the release PR, and editing the text later does not remove them. Write plain text such as `vite-plus 1.5.0` instead.

### 4. Collect links and watch CI

After all PRs are open, list them in a table for review. Give the project, the PR link, the base, the prerelease, the assignee, and the CI status. Then check the CI of each PR for failures that the **upgrade** caused:

```bash
gh pr checks <PR#> --repo vite-plus-ecosystem-ci/$name
```

An upgrade failure has two marks: the prerelease does not resolve, build, or test, and the error text names the prerelease version. Other failures come from the project itself or from the infrastructure. Examples are a missing database service, a network error, or unrelated lint. Read the log when a job fails during install:

```bash
gh api repos/vite-plus-ecosystem-ci/$name/actions/jobs/<job-id>/logs
```

### 5. Close the PRs when the release ships

A smoke-test PR is disposable. It exists to produce one CI run against one preview build, and it is worthless once that build is superseded. Close every PR of the cycle after the release ships.

Nobody did this for the first five cycles, and the org reached 310 open prerelease PRs, of which only 57 belonged to the current release. That backlog is not free. Each fork accumulates roughly five stale drafts, which buries the current PR in the fork's list, and every one of them re-runs its whole CI matrix whenever the tracked branch is force-synced.

Close a cycle by its build SHA:

```bash
sha=<superseded-preview-sha>
gh api graphql -f query='query($q:String!){search(query:$q,type:ISSUE,first:100){nodes{... on PullRequest{number repository{name}}}}}' \
  -f q="org:vite-plus-ecosystem-ci is:pr is:open in:title $sha" \
  --jq '.data.search.nodes[] | "\(.repository.name) \(.number)"' |
while read -r name number; do
  gh pr close "$number" --repo "vite-plus-ecosystem-ci/$name" --delete-branch
done
```

`--delete-branch` matters as much as the close. The test branch is named for the preview SHA, so leaving it behind keeps a dead ref on the fork forever.

Closing does not lose the test-branch fixes. Each closed PR's commits stay reachable at `refs/pull/<N>/head`. Before the next sweep, re-apply the previous cycle's fixes (supply-chain exemptions, runner-label maps, added workflows) to the new test branch:

```bash
git fetch origin "refs/pull/$number/head"
git log --oneline FETCH_HEAD --not "source/$branch"   # skip the upgrade commit itself
git cherry-pick <fix-commit>
```

Re-apply a fix by hand when upstream changes make the cherry-pick conflict. Find each fork's previous PR with `gh pr list --repo vite-plus-ecosystem-ci/<name> --state all`; an org-wide `gh search` stops at 100 results and silently misses forks.

Do not carry every old fix forward unchanged:

- Drop a fix that upstream made obsolete. For example, a config override that disables a rule for some files can turn upstream's newer inline disable comments into "unused directive" errors.
- Redo a fix that pins tool versions, such as restored `oxfmt` or `oxlint` devDependencies, with the versions that the current build bundles. A cherry-picked pin from an older cycle can leave lockfile entries for an older preview, and the frozen install then fails with `Broken lockfile: no entry for ...`.

### Re-sweeping on a new preview build

When the release branch picks up commits that change bundled tools or `vp migrate`, the release needs a new build and a new sweep. Start each fork from its current test branch, so every fix from the previous build carries over, not only the previous cycle's. Order matters:

- Fixes that touch only workflows, configs, or supply-chain gates apply before migrating.
- Commits made after the old upgrade commit (formatting of migrate-written files, regenerated lockfiles, restored dependencies) apply only after the new upgrade commit. Retry them there. When only a lockfile conflicts, keep the new lockfile and refresh it once at the end. If the re-applied commit also changes `package.json`, reinstall before you push: a frozen install in the fork's CI fails when `package.json` and the lockfile disagree.
- Drop a formatting commit that would add migrate-generated keys to `package.json` or a workspace file before migrate runs. It breaks the pre-migrate install. For example, an added `overrides` block that points at a catalog entry migrate has not written yet makes bun fail with `failed to resolve`.

Then open new PRs and close the superseded ones with `--delete-branch`. Report results per build, so a partial repeat is never mistaken for a full one.

## Filtering irrelevant fork-CI failures

Across the full catalog, most red checks say nothing about the release. Put every failure into one of the classes below before you make a conclusion. Then report the count for each cause. Do not report only "N failed". `ecosystem.json` records the known per-repo cases in `notes`, so read those first.

**1. Registry-bridge fetch flakes.** These are re-runnable, and they are the most common false alarm. The bridge sometimes drops tarball requests under load. pnpm then reports `error (23). Will retry`, or the install fails with `ECONNRESET  aborted`. The platform binding is the dangerous case, because `@voidzero-dev/vite-plus-<platform>` is an **optional** dependency. When its download uses all of pnpm's retries, pnpm skips the package and still reports a successful install. The job then fails much later, at the first command that loads the binding:

```
Error: Cannot find native binding. npm has a bug related to optional dependencies
(https://github.com/npm/cli/issues/4828). Please try `npm i` again after removing
both package-lock.json and node_modules directory.
  cause: Cannot find module '@voidzero-dev/vite-plus-linux-x64-gnu'
```

**Read this message carefully. It reports a local `node_modules` resolution failure. It says nothing about the registry.** Node reports only that the package is absent from this install. Nothing in this message checked the registry. NAPI's generated loader adds the sentence about the npm optional-dependency bug to every binding-load failure. That sentence points the reader to a packaging or publishing cause, which is almost always the wrong cause here. The bridge publishes every platform package for every commit build. The packument URL serves the package correctly while CI fails in this way.

Confirm the state instead of an assumption:

```bash
VERSION=0.0.0-commit.<sha>
curl -s "https://registry-bridge.viteplus.dev/@voidzero-dev%2fvite-plus-linux-x64-gnu" \
  | python3 -c "import json,sys; print('$VERSION' in json.load(sys.stdin)['versions'])"
```

`True` shows that the bridge published the package and that the install dropped it. The failure is then a flake, so re-run the job:

```bash
gh run rerun <run-id> --failed --repo vite-plus-ecosystem-ci/$name
```

Only `False` shows a publishing problem. Always search the install step for `error (23)` and `ECONNRESET` before you give this failure a different cause.

**2. Preview-build artifacts.** The `0.0.0-commit.<sha>` version string itself causes these failures. They cannot occur for a real npm release. The recurring ones are:

- pnpm `ERR_PNPM_TRUST_DOWNGRADE` ("possible package takeover")
- npm `ETARGET` or `notarget`
- bun and pnpm minimum-release-age (`ERR_PNPM_NO_MATURE_MATCHING_VERSION`)
- `ERR_PNPM_TARBALL_URL_MISMATCH`, or a failed supply-chain policy check against the bridge tarball URLs
- `ERR_PNPM_INVALID_PEER_DEPENDENCY_SPECIFICATION`, when a project declares `vite` as a peer dependency
- a Docker build whose context does not contain the bridge `.npmrc`
- a check that compares the Vite+ block that `vp config` writes into `AGENTS.md`: preview builds put the PR's docs preview origin into that block, while release builds use `https://viteplus.dev`. Refresh the block on the test branch (`vp run prepare` or `vp config`) and commit it.
- two `vite-plus` versions in `pnpm why`: the prerelease does not match `*`, so a package with an optional `vite-plus: '*'` peer (oxlint, oxfmt) can keep a stale `vite-plus` from the old lockfile
- a project check that queries `vite@*` or `vite-plus@*` and finds nothing, such as a phantom-override check
- npm 10 `Unable to resolve reference $vite-plus` on a nested `overrides` entry

Confirm the last three by swapping the commit version for a real release in a scratch copy, or with the previous-release control.

**3. Fork infrastructure.** The fork is not the upstream repo, so it does not have the secrets and app installations of the upstream. The recurring cases are:

- `The app https://github.com/apps/pkg-pr-new is not installed on vite-plus-ecosystem-ci/<repo>`
- `Failed to replace env in config: ${NODE_AUTH_TOKEN}`
- `Password required` from a container-registry login
- a third-party service such as CodSpeed that returns `401 Unauthorized`

Do not fix these for each release. Record them in `notes`. Most of them are in the "Checks that count as passing" list below, so a fork that fails only these checks scores as a pass.

**4. Project policy checks that a bot PR can never satisfy.** For example:

- a `check-label` job that requires a `changelog:***` label
- a commitlint rule that rejects the long `test: upgrade vite-plus to prerelease 0.0.0-commit.<sha>` subject
- a `Validate branch name` job that rejects the dots in the required `update-vite-plus-prerelease-test-<version>` branch name; "Smoke-test via a fork PR" gives the per-project rename
- a `knip` or `check-overrides` meta-check that fails when dependencies change

**5. Project-side breakage that a regenerated lockfile exposes.** The harness deletes the lockfile. A package that resolved a dependency only through hoisting then fails, because the project never declared that dependency. This is not a vite-plus problem. **Search for both phrasings**, because the wording depends on the module system and one pattern alone is easy to miss. ESM reports `Cannot find package 'oxfmt' imported from ...`. CJS reports `Cannot find module 'esbuild'`. The importer is not always the project's own code. A third-party package can also import a bare specifier that only hoisting resolved before.

**6. Stale pins.** A fork pinned several releases back, for example to `0.1.x`, does not test the release under review. `vp migrate` then does a multi-release jump, and any type error is evidence about that jump instead of the candidate. **Give the most weight to the forks pinned to the immediately previous release.** Re-pin stale forks between releases.

A failure is a regression only when it occurs on the candidate and does **not** occur on the previous release. Prove this with an isolated control. Do not assert it:

```bash
VP_HOME=$HOME/.cache/vp-control-<prev> VP_VERSION=<prev> VP_NODE_MANAGER=no bash packages/cli/install.sh
cd <project> && VP_HOME=$HOME/.cache/vp-control-<prev> VP_NODE_MANAGER=no \
  PATH="$HOME/.cache/vp-control-<prev>/bin:$PATH" vp migrate <project> --no-interactive
```

Run the control from **inside the project directory**. If you run it from a vite-plus checkout, `vp` resolves the local `packages/cli/dist` and not the pinned release. That result is not a valid comparison.

## Making a fork's CI usable

Apply the two fixes below to the **test branch only**. Never apply them to the tracked branch. The tracked branch must differ from upstream only by the changes that a release test needs.

### Forks with no PR CI

Some forks have no workflow that a `pull_request` event triggers. The test PR then reports "no checks", and it proves nothing. **Add the workflow yourself, on the test branch, rather than reporting "no checks" and moving on.** Keep doing this each release until the fork's own repo runs a verifiable workflow on pull requests, then delete the added file.

The workflow must exercise the pinned vite-plus, and it must use the setup that the project already uses. Copy the `setup-vp` step out of an existing workflow in the repo, so the node version and install mode match:

```yaml
# .github/workflows/ecosystem-ci-build.yml
name: ecosystem-ci build
on:
  pull_request:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: voidzero-dev/setup-vp@v1
        with:
          node-version: '24'
          cache: false
          run-install: true
      - name: vp check
        run: vp check
      - name: vp build
        run: vp build
```

Run **both** `vp check` and `vp build`. `vp check` covers format, lint, and type-check, which is where an oxlint or oxfmt bump shows up; `vp build` covers the Vite and Rolldown path. A build-only job misses the whole toolchain half of a release. Prefer the built-in `vp build` over `vp run build` unless the project's `build` script does extra work that matters, in which case run that instead.

Head the file with a comment saying why it exists and when to delete it, so nobody mistakes it for the project's own CI. Record the repo in `notes`.

**Run both commands locally before you push the workflow.** A fork that has never had CI has never had these commands run against it, so it usually has pre-existing failures that have nothing to do with the release. Fix those on the test branch too, or the workflow you just added goes red and still proves nothing. `redis-me` is the worked example: `vite.config.ts` uses `path`, `process`, and `import.meta.dirname`, but `@types/node` was absent and `tsconfig.json` limited `types` to `vite/client`, so `vp check` failed with three type errors before the upgrade was ever in question.

### Forks that publish a preview package

Many forks run a `pkg-pr-new`, snapshot, or release step on every pull request. That step needs a GitHub App, an npm token, or a deploy target that the fork does not have, so it always fails. It also publishes nothing you want published from a test branch, and it exercises no part of the pinned Vite+. Left alone it is the single largest source of red checks across the catalog.

Skip the step on the test branch instead of explaining it away in `notes`. Gate it on the fork org, so the change stays correct if it ever reaches upstream:

```yaml
      # Ecosystem-ci smoke test: publishing a preview package needs a GitHub App or
      # token the fork does not have, and it does not exercise the pinned Vite+.
      - name: Publish preview package
        if: ${{ github.repository_owner != 'vite-plus-ecosystem-ci' }}
        run: <the project's existing publish command>
```

Gate the **step**, not the job, whenever the job also builds or tests. Those steps are real signal and you want to keep them; only the publish must go. Gate the whole job only when publishing is all it does. A bare `- run: ...` step has nowhere to put a condition, so give it a `name:` first.

Finding them is the part people get wrong: the failing check is often named `build` or `validate`, not `publish`, because the publish step lives inside a validation job. Do not filter by check name. Read the failing steps of every failing job:

```bash
gh pr checks "$url" --repo "vite-plus-ecosystem-ci/$name" | awk -F'\t' '$2=="fail"{print $4}' |
  while read -r link; do
    jid=${link##*job/}; jid=${jid%%\?*}
    gh api "repos/vite-plus-ecosystem-ci/$name/actions/jobs/$jid" \
      --jq '.steps[]|select(.conclusion=="failure")|.name'
  done
```

Confirmed step names so far: `Publish`, `Publish preview package`, `Publish packages (retry on transient failures)`, `Publish snapshot package`, `Create a snapshot version`, `Release`, `Run vp dlx pkg-pr-new publish`, `Run nlx pkg-pr-new publish`, and `Deploy website to Void`.

### Forks on third-party runners

A self-hosted or third-party runner label resolves only for the upstream org. On a fork, every job then waits in the queue, and the PR never reports a result. Change the labels to the GitHub-hosted equivalents on the test branch:

| Third-party label | GitHub-hosted |
| --- | --- |
| `blacksmith-32vcpu-ubuntu-2404` | `ubuntu-24.04` |
| `blacksmith-32vcpu-ubuntu-2404-arm` | `ubuntu-24.04-arm` |
| `blacksmith-32vcpu-windows-2025` | `windows-2025` |
| `blacksmith-12vcpu-macos-15` | `macos-15` |
| `blacksmith-6vcpu-macos-latest` | `macos-latest` |
| `depot-ubuntu-24.04-arm-32` | `ubuntu-24.04-arm` |
| `depot-ubuntu-24.04-arm` | `ubuntu-24.04-arm` |
| `depot-ubuntu-24.04-4` | `ubuntu-24.04` |
| `depot-ubuntu-24.04` | `ubuntu-24.04` |
| `namespace-profile-<name>-linux-amd64` | `ubuntu-latest` |
| `namespace-profile-<name>-windows-amd64` | `windows-latest` |

Replace the longest label first. Replace the `-arm` label before the plain label, so that no partly rewritten string remains. Runner-specific **actions** need more work than a label change, and that work is usually not worth the cost. Examples are `useblacksmith/begin-testbox`, `useblacksmith/run-testbox`, and cache actions of the same provider. Leave those jobs in the failed state, and record them in `notes`. One exception: `namespacelabs/nscloud-checkout-action` takes the same inputs as `actions/checkout`, so replace it.

GitHub-hosted runners are smaller than most third-party runners. Heavy test suites can then time out, and tests that derive thread counts from the CPU count can fail. Classify those as fork infrastructure.

A `pull_request_target` workflow, such as a labeler, runs the definition from the base branch, so a label change on the test branch does not reach it. Ignore those queued jobs.

### Supply-chain gates that reject the preview build

A project can configure its package manager to refuse a package that is new or that lacks provenance. The install then fails before any test runs, so the fork produces no signal at all. Do not report these as failures and move on. Fix each one on the test branch, then rerun the migrate. Every fix below is a one-line config change.

| Gate | Error you see | Test-branch fix |
| --- | --- | --- |
| pnpm `trustPolicy: no-downgrade` | `ERR_PNPM_TRUST_DOWNGRADE ... (possible package takeover)` | Add `trustPolicyExclude: [vite-plus, "@voidzero-dev/*"]` to `pnpm-workspace.yaml`, creating the key when the project sets only `trustPolicy` |
| pnpm `minimumReleaseAge` | `ERR_PNPM_...` naming a too-new version | Add the same names to `minimumReleaseAgeExclude` |
| pnpm `strictPeerDependencies: true` | `ERR_PNPM_PEER_DEP_ISSUES` | Set `strictPeerDependencies: false` |
| npm `min-release-age=N` in `.npmrc` | `npm error code ETARGET ... with a date before <date>` | Set `min-release-age=0` |
| bun `minimumReleaseAge` in `bunfig.toml` | `was published within minimum release age of N seconds` | Set `minimumReleaseAge = 0` |
| Yarn age gate (`npmMinimalAgeGate`, on by default in Yarn 4.18) | `YN0016: ... All versions satisfying ... are quarantined` | Add `vite-plus` and `'@voidzero-dev/*'` to `npmPreapprovedPackages` in `.yarnrc.yml`, creating the key if needed |

Three details that cost time if you do not know them:

- **`trustPolicy` also fires on unrelated third-party packages.** pnpm compares every earlier-published version across **all** majors, so a package whose other major line has provenance trips the check ([pnpm/pnpm#10202](https://github.com/pnpm/pnpm/issues/10202)). `semver@6.3.1` and `cytoscape@3.34.1` are confirmed cases. A regenerated lockfile is what exposes them. Add the offending name to `trustPolicyExclude` too, with a comment pointing at the upstream issue.
- **Glob support differs between the two pnpm settings and bun.** `@voidzero-dev/*` matches in pnpm's `trustPolicyExclude` and `minimumReleaseAgeExclude`. It does **not** match in bun's `minimumReleaseAgeExcludes`; only exact names work there, so set `minimumReleaseAge = 0` rather than listing every platform package.
- **A release-age gate is not purely a preview-build artifact.** `trustPolicy` is, because real releases are published with provenance and bridge builds are not. A release-age gate keys off publish time, so it rejects a *real* `vite-plus@X.Y.Z` on release day too and only clears a few days later. Say which of the two you are looking at when you report it.
- **A gate without an exclude list.** pnpm 11 projects often set `minimumReleaseAge` with no `minimumReleaseAgeExclude`, and `vp migrate` then writes its own list, which covers vite-plus, oxlint, oxfmt, and Vitest but not `@oxc-project/*`. Create the list on the test branch before migrating.
- **Yarn 4 gates projects that configure nothing.** Yarn 4.18.1 defaults `npmMinimalAgeGate` to 1440 minutes, so it quarantines the preview build even when `.yarnrc.yml` sets no gate. `vp migrate` preapproves only `vitest` and `@vitest/*`, so add `vite-plus` and `'@voidzero-dev/*'` before migrating. Like pnpm's gate, it also holds back a real release for its first day.
- **Fresh packages that Vite+ pins trip release-age gates too.** Core pins exact versions of packages such as `@oxc-project/runtime` and `@oxc-project/types`. When those were published inside the project's window, add `@oxc-project/*` (or the named package) to `minimumReleaseAgeExclude`. For Yarn, add them to `npmPreapprovedPackages`, together with a fresh `oxfmt` and `'@oxfmt/*'` when the build pins one. This is the project's policy, not a vite-plus bug, and it also affects the real release until the packages age.

### Known `vp migrate` gaps

These are vite-plus bugs that real users hit too, not preview-build artifacts. Each one existed in at least two consecutive releases. Fix them on the test branch so the fork still gives a signal, and record the affected forks in `notes`:

- **Bun `package.json` catalogs.** Migrate rewrites `@vitest/*` dependencies (such as `@vitest/coverage-v8` or `@vitest/ui`) to `catalog:` but adds no matching catalog entry, so the install fails with `@vitest/...@catalog: is not in the catalog`. Add the entries at the bundled Vitest version, in `catalog` or `workspaces.catalog`, and reinstall.
- **Format settings in `oxfmt.config.ts`.** Migrate detects `.oxfmtrc.json` and `.oxfmtrc.jsonc` only. It formats the files whose imports it rewrites with oxfmt defaults (double quotes, semicolons), which can touch more than 100 test files, and the project's format check then fails. Point `fmt` in `vite.config.ts` at the project config and reformat exactly those files.
- **`tsdown --config <file>`.** Migrate rewrites it to `vp pack --config <file>`, but `vp pack` has no `--config` option, so it takes the file as an extra entry and the build fails in the dts plugin (`... received "../../tsdown.config.d"`). Drop the option and move the config into `vite.config.ts`.
- **Projects without a lockfile.** On a clean clone, migrate selects pnpm and writes `catalog:` specs and pnpm files. A project whose CI installs with npm then fails with `EOVERRIDE`. Generate an untracked `package-lock.json` before you migrate, or convert the test branch back to npm: pin the preview versions in `devDependencies` and `overrides`, and drop the generated pnpm files.

### Forks pinning an old pnpm

**pnpm 9.9.0 stalls forever installing through the registry bridge.** The process sits at 0% CPU with no output and no error, which reads like a vite-plus hang and is not one. The same project installs normally with a current pnpm.

Check `packageManager` in `package.json`. If it pins pnpm `<= 9.9.0`, bump it to the latest v9 on the test branch before you conclude anything:

```bash
npm view pnpm@9 version   # latest v9
```

Keep it on the same major, so the lockfile format does not change. Only bump the pin; do not touch the lockfile by hand.

## Fixing lint failures after an oxlint upgrade

A vite-plus release that bumps oxlint makes new rules fire on code that passed before. This is the single largest class of fork-CI failure after a release, and most of it is fixable. Work in this order and stop at the first step that clears the errors:

1. **`vp lint --fix`.** This clears every autofixable rule. On one project it removed 383 of 1099 errors across 160 files.
2. **Fix the code.** Use the rule's `help:` text. Prefer mechanical, behaviour-preserving edits: wrapping a concise arrow body in a block for `no-promise-executor-return`, renaming a deprecated field, rendering a looked-up component through `createElement` for `react/static-components`.
3. **Turn the rule off in the project's own config** when a code fix would change behaviour or fight an idiom the codebase uses deliberately. `.sort()` mutates in place and `toSorted()` does not, so `unicorn/no-array-sort` is not a safe mechanical rewrite. Neither is unpicking `??=` lazy init for `no-multi-assign`, nor restyling several hundred declarations for `one-var` and `sort-vars`.

Step 3 is legitimate rather than a cop-out when the project opts whole categories (`style`, `pedantic`, `restriction`, `nursery`) into `error` and then disables individual rules it disagrees with. That config shape is common, and adding one more entry follows the project's own intent. Check whether it already disables sibling rules such as `sort-imports` and `sort-keys`.

Traps:

- **A `rules` key added after a spread replaces the whole inherited map.** With `lint: { ...config.lint, rules: { ... } }` you silently drop every rule the shared config disabled; one project went from 5 errors to over 2600. Always spread first: `rules: { ...config.lint?.rules, 'my-rule': 'off' }`.
- **Ignore errors that only exist locally.** `Cannot find module '../../dist/...'`, an unbuilt workspace package, or an ungenerated Prisma client are artifacts of not having run the project's build. CI builds first and never sees them. Do not chase them.
- **Re-lint and re-test after every code fix, and baseline the failures.** Dropping an unused `test.each` callback parameter breaks the callback's arity and produces fresh type errors. Before blaming your edit for a failing test, stash your changes and rerun: several of these projects have pre-existing failures.
- **A disable comment above a multi-line type assertion stops working.** Since oxlint-tsgolint 7.0.2002, `typescript/no-unsafe-type-assertion` reports on the `} as T` line, and oxlint matches `oxlint-disable-next-line` against that line ([oxc-project/oxc#27084](https://github.com/oxc-project/oxc/issues/27084)). Move the comment to the line before `} as T`, or wrap the statement in an `oxlint-disable` / `oxlint-enable` block. With `reportUnusedDisableDirectives`, the old comment also becomes an unused-directive error. oxlint-tsgolint 7.0.2004 reverts this ([oxc-project/tsgolint#1271](https://github.com/oxc-project/tsgolint/pull/1271)): disable comments above the statement apply again, so drop test-branch commits that moved them, and rebuild oxlint baselines that record diagnostic positions.
- **Keys that migrate inserts can break sort rules.** `sort-keys` and perfectionist `sort-objects` flag the keys migrate adds to `vite.config.ts`. `vp lint --fix` reorders them.
- **Rules that key on `vitest` imports go quiet.** After migrate rewrites `vitest` imports to `vite-plus/test`, third-party rules that match the `vitest` import stop firing, and their disable comments become unused.

## CI caveats

- **Scripts that run the `vite` binary break after migrate.** `vp migrate` points `vite` at `@voidzero-dev/vite-plus-core`, which ships no `vite` executable, and it also rewrites catalog entries and scoped overrides that deliberately pin a real `vite`. Scripts that call `node_modules/.bin/vite`, `vite/bin/vite.js`, or `pnpm exec vite` then fail. On the test branch, restore upstream's real `vite` pin or switch the script to `vp`.
- **GitHub can disable Actions on a fork without the setting showing it.** The PR reports no checks, the permissions API still says `enabled: true`, and `gh workflow run` fails with `Actions has been disabled for this repository`. Only an org owner or GitHub Support can restore it. Until then, run the fork's main CI commands locally against the preview and report that evidence separately. Check every fork before a sweep, because a PR with no checks can look like a pass in a tally:

  ```bash
  jq -r '.repos[].name' ecosystem.json | while read -r name; do
    printf '%s\t' "$name"
    gh api "repos/vite-plus-ecosystem-ci/$name/actions/runs?per_page=1" --jq '.workflow_runs[0].created_at // "none"'
  done
  ```

  A last run older than the previous sweep, while that sweep opened PRs on the fork, means that Actions is off. In the v1.5.0 sweep, nine forks had their last run on 2026-10-14 and one on 2026-10-22. Move such forks to "Excluded repos" until Actions runs again, unless the release manager keeps a fork for local verification. For a kept fork, say so in its `notes`, list its main CI commands there, and run them locally against the preview in every sweep. `npmx.dev`, `tiptap`, `cloudflare-os`, `yaak`, `fate`, `kaneo`, and `graph-explorer` are kept this way. `hono` was kept this way until its workflows ran again on 2026-12-16.
- **A full sweep can use up the org's macOS runners.** macOS jobs then wait an hour or more and end as cancelled, with no runner name and no steps. `gh pr checks` puts them in the `cancel` bucket, not in `fail`, so a tally that counts only passed and failed checks reports the PR as green although these jobs never ran. Count cancelled checks separately and list each PR that has them. After the load drops, rerun them with `gh run rerun <run-id> --failed`, and do this before you close the PRs. In the v1.11.1 sweep, 39 macOS jobs on 17 PRs were cancelled this way. `anywidget` runs its JavaScript jobs only on macOS, so its PR had no JavaScript result, and the `cli (macos-latest)` gate of `cloudflare-cf` failed with `SHARD_RESULT: abandoned`.
- **A PR that conflicts with its base gets no `pull_request` runs.** GitHub does not run `pull_request` workflows while a PR has a merge conflict, so the PR reports no checks, the same as a fork without Actions. Check that `gh pr view <number> --json mergeable` is not `CONFLICTING`. If it is, rebuild the test branch on the current tracked branch, apply the test-branch fixes again, and migrate again. `matterviz` and `saasyland.com` needed this in the v1.9.0 sweep.
- **Jobs gated on the upstream owner skip on the fork.** Some workflows run a job only when `github.repository_owner` is the upstream org, so the PR shows only skipped checks. If the job needs no secrets, add the fork org to the gate on the test branch, for example `(github.repository_owner == 'cloudflare' || github.repository_owner == 'vite-plus-ecosystem-ci')`. Keep release, bot, and AI-review jobs gated. `cloudflare-cf` is the example.
- **A failing lint job can hide the tests.** When later jobs `needs:` a lint job, a finding from the upgraded Oxlint skips the tests and the build. On the test branch, add `if: ${{ !cancelled() && (success() || github.repository_owner == 'vite-plus-ecosystem-ci') }}` to those jobs, so that the fork still reports them. `gitify` is the example.
- A `push` event triggers the CI of some forks, and a `pull_request` event does not. `notes` flags these forks; `codiff` and `delta-comic` are examples. A PR against them does not run their CI. If you need PR CI, add a `pull_request` trigger to the `on:` block of the workflow **inside the ecosystem-ci PR**. Do not add it as a separate commit on the tracked branch. The fork then stays clean against upstream.
- Keep the tracked branch clean. Do not commit unrelated changes to it. It must differ from upstream only by the changes that a release test needs.
- **Do not run `vp fmt` blindly before committing.** The advice to run it exists because a newer oxfmt formats files the previous one left alone. On a project that oxfmt has never formatted, it rewrites the whole tree: one commit reached 562 files and 73k lines, which buries the upgrade and makes the PR unreviewable. Check `git diff --stat` first. If the count is far above the file count that `vp migrate` reported as rewritten, drop the `vp fmt` and commit the migration alone.
- **A non-standard installer does not resolve preview builds.** The preview-build smoke test needs the project's CI to resolve `vite-plus@0.0.0-commit.<sha>` through the registry bridge in `.npmrc`. This works for npm, pnpm, yarn, and bun. It fails for an installer that ignores the `registry=` line in `.npmrc` or that uses its own registry. `cnpmcore` is the known case: its CI installs with `utoo` (`ut`, through `utooland/setup-utoo`), which resolves against public npm and returns a 404 for the commit build (`No matching version found ... from N available versions`). Check the CI install step of a candidate repo before you trust its fork-CI result. Record each known case in `notes`.
- **A registry-scanning proxy can also block the bridge.** A CI that installs behind a supply-chain proxy, such as Socket Firewall (`sfw vp install`), can fail to reach `registry-bridge.viteplus.dev` at all and report `ERR_PNPM_META_FETCH_FAIL` / `ERR_PNPM_RESOLVING_NPM_RESOLVER_NETWORK_ERROR`. Confirm the bridge itself is healthy with `curl` before you call it a bridge outage. A real npm release resolves from `registry.npmjs.org` and is unaffected.

## Maintaining the catalog

### Add a repo

```bash
upstream=<owner/repo>; name=<fork-name>; branch=<branch>

# 1. fork with a stable name, keeping all branches so a non-default tracked branch is included
gh repo fork "$upstream" --org vite-plus-ecosystem-ci --fork-name "$name" --clone=false

# 2. enable Actions
scripts/enable-actions.sh "$name"

# 3. add an entry to ecosystem.json (name, upstream, branch, packageManager, monorepo, notes)
```

Set the fields as follows.

- **`packageManager`.** Use the `packageManager` field of `package.json` when the project has one. Only when that field is absent, derive the value from the committed lockfile: `pnpm-lock.yaml` gives pnpm, `bun.lock*` gives bun, `yarn.lock` gives yarn, `package-lock.json` gives npm, a `package.json` alone gives node, and no such file gives other. The lockfile alone is not reliable, because some repos ignore their lockfile in `.gitignore`. For example, `cnpmcore` commits no lockfile and declares `npm`.
- **The CI install step.** Check how the project's CI installs dependencies, because a non-standard installer breaks the preview-build smoke test. `cnpmcore`'s CI installs with `utoo` (`ut`), which does not resolve `vite-plus@0.0.0-commit.<sha>` through the bridge `.npmrc`. Its smoke test therefore fails during dependency resolution. Record this in `notes`.
- **`monorepo`.** Set this field when the project has a `workspaces` field, a `pnpm-workspace.yaml` file, or a `packages/` directory.

### Find new candidates

The catalog grows by chance otherwise, and it drifts toward whatever the last person happened to notice. Sweep for real consumers instead. Search code for the dependency and for `vp` in scripts, then verify each hit by reading its root `package.json`, because the legacy search engine tokenizes and returns many false positives:

```bash
for q in '"vite-plus" filename:package.json' '"vp check" filename:package.json' \
         '"vp test" filename:package.json'  '"vp build" filename:package.json' \
         '"vp lint" filename:package.json'  '"vp fmt" filename:package.json' \
         '"vp config" filename:package.json' '"vite-plus" filename:pnpm-workspace.yaml' \
         '"@voidzero-dev/vite-plus-core"'   '"voidzero-dev/setup-vp"'; do
  gh search code "$q" --limit 100 --json repository --jq '.[].repository.nameWithOwner'
  sleep 7   # code search allows 10 requests per minute
done | tr 'A-Z' 'a-z' | sort -u
```

A repo qualifies when it declares a `vite-plus` dependency or runs `vp` in a script. Subtract `.repos[].upstream` and the excluded list from the result. The 2026-08-26 sweep returned 256 uncatalogued consumers, 28 of them at 1k+ stars, so expect the leftover set to stay large. Each query caps at 100 results, so the total is a lower bound.

Rank what is left on four things, in this order:

1. **Coverage the catalog lacks.** This beats star count. The same sweep found the catalog held 48 pnpm repos and not one yarn repo, so `vp migrate` and the yarn install path went untested every release. `react-hookz-web` was added for that reason alone.
2. **A `pull_request` workflow that needs no secrets.** Without one the fork produces no signal. Read the `on:` block, then grep the file for `secrets.` and for `blacksmith` or `self-hosted` runners.
3. **Depth of `vp` use.** Count the scripts that invoke `vp`. A repo with one `vp fmt` script tests almost nothing; `orval` has 19.
4. **Star count**, last.

Prefer a project pinned to the previous release, since it exercises a real upgrade. Only 8 of those 256 were on `0.2.9`, while 109 tracked `catalog:` and 33 tracked `latest`, so pinned-to-previous is scarce and worth keeping when you find it.

### Remove a repo

Delete the entry of the repo from `ecosystem.json`. You can also delete the fork with `gh repo delete vite-plus-ecosystem-ci/<name>`, but the fork does no harm, and tooling reads only the manifest. Add a line to "Excluded repos" below. The next person then does not add the repo again and repeat the work.

### Excluded repos

These repos are deliberately out of the catalog. Do not add one again before you correct the cause.

| Repo | Why |
| --- | --- |
| `vize` (`ubugeeei/vize`) | Its CI cannot give a usable release signal. Every workflow targets Blacksmith runners that do not resolve on a fork, so every job waits in the queue until you rewrite the labels. `e2e.yml` also uses `useblacksmith/*` actions, which a label change cannot fix. The `app-readiness` E2E matrix then stays in the failed state. Upstream also moves fast, more than 80 commits in a day, so a fork synced at the start of a release is stale when the PR runs. The cost to keep this fork green is more than the value of its signal. |
| `cnpmcore` (`cnpm/cnpmcore`) | Its CI installs with `utoo` (`ut`, through `utooland/setup-utoo`). `utoo` ignores the bridge `registry=` line in `.npmrc` and resolves against public npm, so a `0.0.0-commit.<sha>` build returns a 404. Every job then fails, and 135 test files fail, for a cause that cannot occur with a real npm release. Its fork CI gives no information for a preview-build smoke test. |
| `mlx-node` (`huggingface/mlx-node`) | Both failing jobs are Rust jobs (`cargo test`, `-p mlx-core --test kquant_ggml_parity`), and they do not exercise vite-plus. Its JS surface is too small for the triage cost. |
| `tech-interview-handbook` (`yangshun/tech-interview-handbook`) | This Docusaurus site fails its build with a webpack error, `ProgressPlugin ... does not match the API schema`, which is unrelated to vite-plus. It has no passing check to balance that failure. |
| `zerobyte` (`nicotsx/zerobyte`) | It costs work every release and returns nothing. Its `bunfig.toml` sets `minimumReleaseAge = 259200`, so bun refuses any fresh publish and the upgrade needs a test-branch patch every time. Once past that, its own dependency set breaks: a regenerated lockfile pairs `@better-auth/api-key@1.6.27` with `@better-auth/core@1.7.1`, which no longer exports `getIp`, and that one skew fails `build`, `typecheck`, and seven test files. Its `lint` script also hardcodes `node ./node_modules/oxlint/bin/oxlint`, a path the vite-plus toolchain model does not create. No check is left that says anything about the release. |
| `BlockNote` (`TypeCellOS/BlockNote`) | GitHub disabled Actions on the fork: `gh workflow run` fails with `Actions has been disabled for this repository` while the permissions API still reports `enabled: true`, so test PRs get no checks. Only an org owner or GitHub Support can restore it. Re-add the fork once Actions runs again. |
| `dify` (`langgenius/dify`) | GitHub disabled Actions on the fork: `gh workflow run` fails with `Actions has been disabled for this repository` while the permissions API still reports `enabled: true`, so test PRs get no checks. Only an org owner or GitHub Support can restore it. Re-add the fork once Actions runs again. |
| `playground` (`oxc-project/playground`) | GitHub disabled Actions on the fork: `gh workflow run` fails with `Actions has been disabled for this repository` while the permissions API still reports `enabled: true`, so test PRs get no checks. Only an org owner or GitHub Support can restore it. Re-add the fork once Actions runs again. Catalogued as `oxc-playground` until GitHub renamed the fork. |
| `react-doctor` (`millionco/react-doctor`) | GitHub disabled Actions on the fork: `gh workflow run` fails with `Actions has been disabled for this repository` while the permissions API still reports `enabled: true`, so test PRs get no checks. Only an org owner or GitHub Support can restore it. Re-add the fork once Actions runs again. |
| `vinext` (`cloudflare/vinext`) | GitHub disabled Actions on the fork: `gh workflow run` fails with `Actions has been disabled for this repository` while the permissions API still reports `enabled: true`, so test PRs get no checks. Only an org owner or GitHub Support can restore it. Re-add the fork once Actions runs again. |
| `evcc` (`evcc-io/evcc`) | GitHub disabled Actions on the fork: no workflow has run since 2026-10-14, including for the v1.5.0 smoke PRs. Same cause and remedy as `BlockNote`. Re-add the fork once Actions runs again. |
| `freecut` (`walterlow/freecut`) | GitHub disabled Actions on the fork: no workflow has run since 2026-10-14. Same cause and remedy as `BlockNote`. Re-add the fork once Actions runs again. |
| `jaeger-ui` (`jaegertracing/jaeger-ui`) | GitHub disabled Actions on the fork: no workflow has run since 2026-10-14. Same cause and remedy as `BlockNote`. Re-add the fork once Actions runs again. |
| `koel` (`koel/koel`) | GitHub disabled Actions on the fork: no workflow has run since 2026-10-14, and `gh workflow run` fails with `Actions has been disabled for this repository`. Re-add the fork once Actions runs again. |
| `orval` (`orval-labs/orval`) | GitHub disabled Actions on the fork: no workflow has run since 2026-10-14. Same cause and remedy as `BlockNote`. Re-add the fork once Actions runs again. |
| `pdfme` (`pdfme/pdfme`) | GitHub disabled Actions on the fork: no workflow has run since 2026-10-14. Same cause and remedy as `BlockNote`. Re-add the fork once Actions runs again. |
| `rari` (`rari-build/rari`) | GitHub disabled Actions on the fork: no workflow has run since 2026-10-14. Same cause and remedy as `BlockNote`. Re-add the fork once Actions runs again. |
| `video.js` (`videojs/video.js`) | GitHub disabled Actions on the fork: no workflow has run since 2026-10-22, and `gh workflow run` fails with `Actions has been disabled for this repository`. Re-add the fork once Actions runs again. |
| `videojs-v10` (`videojs/v10`) | Upstream moved Video.js v10 to `videojs/video.js` and removed every source file from `videojs/v10`, so the fork has nothing left to test. Video.js was catalogued through the `video.js` fork, which is now excluded too (see below). |
| `monorepo` (`zap-studio/monorepo`) | It does not use vite-plus. Its scripts call `oxlint`, `oxfmt`, `tsdown`, and `vitest` directly through `pnpm exec`, and no script runs `vp`. A version bump therefore changes nothing that its CI executes. Migrate it first if you want it in the catalog. |

### Checks that count as passing

The four classes of failing check below **count as passing** when you score a fork. Each one fails only because the PR is a bot PR on a fork. None of them gives information about the vite-plus release. A fork whose red checks are all in this list is a **pass**, not a partial failure. Do not triage them again for each release. `notes` records the per-repo cases.

| Class | How it presents | Why it never means anything |
| --- | --- | --- |
| `pkg-pr-new` publish jobs | `The app https://github.com/apps/pkg-pr-new is not installed on vite-plus-ecosystem-ci/<repo>`. Often inside a job named `build`, not a job named after the app. | This org deliberately does not install the App. Prefer skipping the step outright, see "Forks that publish a preview package"; count it as a pass only where you have not gated it yet. |
| commitlint / commit-message checks | `header-max-length`, `subject may not be longer than ...` | The test commit's own subject causes it, not the project's code. Keep the subject short (see "Apply the upgrade"), and count any remaining hit as a pass. |
| Third-party benchmark and coverage uploads | CodSpeed and similar services that fail with `401 Unauthorized`, or an installer hash-pin mismatch | The fork has no token for the service. |
| Docker image build/push jobs | `Password required`, `buildx failed`, or `ERR_PNPM_TARBALL_URL_MISMATCH` inside an image build | The fork has no registry credentials. A Docker build context also does not contain the bridge `.npmrc`, so a preview build cannot resolve inside the image. |

Every other check still needs triage. These four are deliberately **not** in the list, and you must read them: PR-label gates, branch-name policy jobs, `knip` and `check-overrides` meta-checks, and jobs that need a plain repository token (`Input required and not supplied: token`). They are usually noise, but each one is specific to its project, so read it.

### Classify by the most specific cause, not the first pattern that matches

Match real causes **before** generic infrastructure and policy patterns. A job log often names `commitlint` or `knip` in a step while the job fails for a different reason. A filter that tests the policy patterns first therefore files real findings as noise, and it gives no warning. Use this order, most specific first:

1. `Lint or type issues found` (newer oxlint), `linter rules JSON is out of date` (oxlint ruleset drift)
2. `Cannot find package '<x>'` or `Cannot find module '<x>'` (undeclared dependency, or a third-party package that imports a bare specifier)
3. `error TS...` (project type errors)
4. test-runner and browser failures (`page.waitForSelector: Timeout`, absent spy matchers under Deno)
5. `Cannot find native binding`, `error (23). Will retry`, `ECONNRESET` (bridge flake, re-run the job)
6. then the counts-as-passing classes above, then policy gates, then `The operation was canceled` (fail-fast collateral)

Check each classification against the log of that failing job. Do not use the log of the repo's first failing job. A repo with several red checks usually has several different causes. If you read only the first log, you give every failure the cause of that one job.

### Drift check (manifest vs actual org repos)

**Run this before a release sweep, not only when maintaining the catalog.** Every tool here iterates `ecosystem.json`, so an org fork that is missing from the manifest is skipped in silence and nobody notices until someone asks why a given project has no PR.

```bash
comm -3 \
  <(jq -r '.repos[].name' ecosystem.json | sort) \
  <(gh repo list vite-plus-ecosystem-ci --limit 500 --json name --jq '.[].name' | grep -v '^\.github$' | sort)
# left-only  = in manifest but not in org (stale entry)
# right-only = fork exists but is not catalogued
```

Every right-only name must be either in the manifest or in "Excluded repos" with a reason. Anything else is an accidental gap: add it, or exclude it explicitly. The excluded repos stay in the org on purpose.

The gap is easy to underrate, so treat the check as a required step rather than a cleanup task. Skipping it in the v0.3.0 sweep hid three forks, and one of them was `cloudflare/vinext`: 8.6k stars, and its `package.json` drives the whole toolchain through `vp config`, `vp run`, `vp check`, `vp lint`, `vp fmt`, and `vp test`. The fork had sat unsynced for seven weeks and 292 commits, and no sweep had ever touched it, because nothing reads the org list. A missing manifest entry produces no error anywhere. It produces silence.

### Detached forks

Some org repos report `parent: null`, so GitHub does not treat them as forks. `gh repo fork` cannot re-link one, and `scripts/setup-local.sh` cannot derive its `source` remote. Detect and repair by hand:

```bash
gh repo view vite-plus-ecosystem-ci/<name> --json parent --jq '.parent.nameWithOwner // "DETACHED"'
git -C "$dir" remote add source git@github.com:<upstream>.git
```

Record the upstream in the manifest entry as usual, and note the detachment in `notes` so the next person does not retry `gh repo fork`. These repos drift the furthest, because nothing syncs them: one was 122 commits behind. Fast-forward it before testing, exactly as for a normal fork.

## How vite-plus references this

The smoke-test step of the `release-manager` skill links here. It does not contain the catalog or the setup steps:

> Smoke-test targets and local setup: https://github.com/vite-plus-ecosystem-ci/.github/blob/main/TESTING.md . Pick a target from `ecosystem.json`, clone on its tracked branch (`scripts/setup-local.sh <name>`), then run `test-pkg-pr-new-migrate.sh`. To validate in the fork's CI, follow "Smoke-test via a fork PR": branch `update-vite-plus-prerelease-test-<version>` synced from `source`, open a draft PR on the fork assigned to the release manager, then watch CI. Any test PR must be opened against the `vite-plus-ecosystem-ci` fork, never the upstream repo.

This split keeps the changes that happen often, such as which repos exist and which branch each one tracks, in this document. It keeps the release process in vite-plus.
