# Agents

This wiki page documents the project-wide agent operating instructions for Artha. The canonical source is `AGENTS.md` in the repository root; this page mirrors its key sections for wiki readers.

## Project identity

**Artha** — an open cross-platform thesaurus based on WordNet, written in pure C using GTK4 and GLib.

* Homepage: https://artha.sourceforge.net/
* Source: https://github.com/manojbaishya/artha-wordnet
* Wiki: https://github.com/manojbaishya/artha-wordnet/wiki
* License: GNU GPL v2 or later (`COPYING`)

## Build system — read-only, self-contained, no system changes

Artha is built exclusively with **xmake** (pinned to **3.1.2** in `deps.json`). xmake is reused from a shared versioned user cache at `~/.artha-cache/xmake-3.1.2/` via `Taskfile.yml`. Nothing is installed to `/usr/local` and nothing is written to `~/.config/artha.conf`. All build artifacts stay inside the gitignored `sandbox/` directory.

```sh
PATH=/usr/bin:$PATH task build
PATH=/usr/bin:$PATH task install
PATH=/usr/bin:$PATH task run
PATH=/usr/bin:$PATH task test
PATH=/usr/bin:$PATH task test-behavioral   # needs Xephyr :94
```

Use `PATH=/usr/bin:$PATH` on hosts where linuxbrew shadows the system toolchain.

## Dependencies (single source of truth: `deps.json`)

Minimum versions enforced at configure time via read-only `pkg-config --modversion` queries (`pc_minimum`).

| Dependency | Minimum | Notes |
|------------|---------|-------|
| `gtk4` | 4.6 | system library, dynamic |
| `glib-2.0` | 2.66 | system library, dynamic |
| `gmodule-2.0` | 2.66 | system library, dynamic |
| `x11` | — | Xlib development headers |
| `wordnet` | 3.0 | `wn.h` + `libwordnet`; linked with `-lwordnet` |

`libenchant-2` and `libnotify` are runtime `dlopen()` dependencies (not build-time). No `dbus-1`/`dbus-glib-1` build dependency.

## Test pyramid — three layers

| Layer | Tool | xmake target | What it covers |
|-------|------|--------------|----------------|
| Unit | GLib GTest | `artha-unit-test` | Pure logic (`wni_strcmp0`, `strip_adj_marker`) |
| Integration | GLib GTest + real WordNet DB | `artha-integration-test` | `wni_request_nyms()` / `wni_free()` vs `/usr/share/wordnet` |
| Behavioural (app + UI) | Gherkin + Python runner | `tests/behavioral/run_tests.py` | Real `artha` binary on scratch HOME / Xephyr `:94` |

GUI tests run on nested Xephyr `:94` only; `:0` is read-only. Scratch `HOME`/`XDG_*` are used; `~/.config/artha.conf` is never touched.

## Issue hierarchy & types

Type order: `epic` > `feature` > `user-story` > `task` > `sub-task` > `bug`.

Parent-child relationships are recorded in issue bodies (`Parent: #N (feature: ...)`) since the formal sub-issues API is unavailable for this repo.

## PR naming, linking, and merge policy

**PR title:** `<TYPE>: <SCOPE> - <TITLE>`, where `TYPE ∈ {epic, feature, user-story, bug, task, sub-task}`.

**Linking / auto-close:** `closes #<issue>` / `fixes #<issue>` in the PR body auto-closes the linked issue on merge.

**Merge policy:**
* Merge to `main` only via PR; no direct push; no force-push after review.
* Squash-merge feature branches; merge commits for PRs into `main`.
* PR + CI status checks required on `main`.
* Only one `In Progress` issue/PR per person at a time.

## Release strategy

Release-train branching model (not strict trunk-based development):

1. **`main`** — always stable.
2. **`release/v-Y26.M11.W{Week-Index-1-Based}`** — unstable staging, cut from `main` every 1–2 weeks.
3. Dev/test branches fan out from the active `release/v-*` staging branch.
4. **`pre-release/v-Y26.M11.W{Week-Index-1-Based}-FeatureSet{i}`** — integration branch for feature branches with shared interaction points.

## Wiki sync

The wiki root page (`Home`) mirrors `README.md` via `.github/workflows/sync-wiki.yml`, which pushes `README.md` → wiki `Home.md` on every push to `main`. Wiki default branch is `master`.

## Wiki navigation

[[Home]] | [[Building]] | [[Testing]] | [[Contributing]] | [[Project-Plan]] | [[Deployment]] | [[Release-Strategy]]
