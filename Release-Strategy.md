# Release Strategy

## Branching model

Artha uses a **release-train branching model** over a stable `main` trunk. `main` is always stable; releases are cut on a 1–2 week cadence.

## 1. `main` — stable trunk

`main` is the always-stable branch. It carries an X-count set of features that have been stabilised through a release cycle.

* No direct pushes; changes enter `main` only through merged PRs.
* Feature branches are squash-merged; PRs into `main` use merge commits.
* Branch protection requires PR + passing CI status checks.

## 2. `release/v-Y26.M11.W{Week-Index-1-Based}` — unstable staging

Every 1–2 weeks (a release cycle), a staging branch is cut from `main` after the previous release cycle closes:

```
release/v-Y26.M11.W{Week-Index-1-Based}
```

* `Y26` = year (e.g. `26` for 2026)
* `M11` = month (e.g. `11` for November)
* `W{Week-Index-1-Based}` = 1-based week index within the month

This branch is **unstable during stabilisation**. Development and test branches fan out from it and develop in their own silos. At the end of the cycle the branch is stabilised and merged back to `main`. `main` is always stable with an X-count set of features.

* Branch protection: **PR-required** — no direct pushes; all changes to `release/v-*` enter via merged PRs. CI status checks must pass before merge.

## 3. Development and test branches

Feature, bug, task, and sub-task branches fan out from the active `release/v-*` staging branch and develop in isolation:

```
release/v-Y26.M11.W{n}
├── feature/...
├── task/...
├── bug/...
└── sub-task/...
```

Each PR is linked to its issue with `closes #<issue>` / `fixes #<issue>` in the PR body, auto-closing the issue on merge.

## 4. `pre-release/v-Y26.M11.W{Week-Index-1-Based}-FeatureSet{i}` — integration stabilisation

When X out of Total_count feature branches have interaction points (shared data structures, algorithms, functionality, code, tests, or non-functional behaviour), a pre-release integration branch is created:

```
pre-release/v-Y26.M11.W{Week-Index-1-Based}-FeatureSet{i}
```

All related feature branches are merged into this branch and tested together to stabilise their interactions. Once stable, it is merged into the `release/v-*` staging branch.

* Branch protection: **PR-required** — no direct pushes; all changes to `pre-release/*` enter via merged PRs. CI status checks must pass before merge.

## Release cycle cadence

| Phase | Duration | Action |
|-------|----------|--------|
| Cut release branch | — | From `main` after the previous cycle closes |
| Develop + stabilise | 1–2 weeks | Feature branches → pre-release (if interactions) → release branch |
| Merge to `main` | End of cycle | Stabilised release branch merged to `main`; `main` remains stable |
| Tag + release | — | Versioned GitHub Release with assets |

## GitHub Release artifacts

When a release tag `vX.Y.Z` is pushed to `main` (only after the release branch is merged back), `.github/workflows/release.yml` is triggered and:

1. Runs xmake release build, `task install` into `sandbox/stage`, then unit + integration tests.
2. Produces a source tarball `artha-X.Y.Z.tar.gz` of `sandbox/stage` plus a `.sha256` checksum file.
3. Builds the Flatpak bundle `org.artha.Artha.flatpak` with flatpak-builder (GNOME 51).
4. Creates a GitHub Release via `gh release create`, marked `prerelease` when the tag contains `-rc`, `-beta`, or `-alpha`, and uploads the tarball, checksum, and Flatpak bundle as assets.

Version single source of truth: `xmake.lua` `set_version()` / `ARTHA_VERSION`. No duplicated version strings across build/CI/packaging. Historical entries (NEWS, ChangeLog, metainfo `<release>`) document past releases and are not updated.

### Dry-run

Before a real release, test `release.yml` on a throwaway tag (e.g. `v0.0.1-smoke`), verify assets upload, then delete the tag and release.

## Is this trunk-based development?

No — not in the strict sense. Trunk-based development requires all developers to integrate into the main trunk at least daily, with feature branches living hours, not days. Artha's model keeps longer-lived release and feature branches with a 1–2 week stabilisation cadence. It is closer to a **release-train / scheduled release-branching model** (GitFlow-lite) than trunk-based development.

## Merge policy (recap)

* Merge to `main` only via PR; no direct push; no force-push after review.
* `release/v-*` unstable staging branches and `pre-release/*` integration branches are also **protected**: PR-required, no direct pushes, CI status checks must pass before merge.
* Squash-merge feature branches; merge commits for PRs into `main`.
* PR title: `<TYPE>: <SCOPE> - <TITLE>`, `TYPE ∈ {epic, feature, user-story, bug, task, sub-task}`.
* PR body: `closes #<issue>` / `fixes #<issue>` to auto-close linked issue.
* Never touch `~/.config/artha.conf`, `/usr/local`, or `:0` (read-only); GUI tests run on nested Xephyr `:94` only; scratch `HOME`/`XDG_*`; ensure `/usr/bin` on `PATH` for host builds; never `/usr/local` or artha-origin flatpak.

## Wiki navigation

[[Home]] | [[Building]] | [[Testing]] | [[Contributing]] | [[Project-Plan]] | [[Deployment]]
