# Testing

[[Home]] | [[Building]] | [[Contributing]] | [[Project-Plan]]

Artha uses a three-layer test pyramid. All tests run on the host with
scratch `HOME`/`XDG_*` directories; GUI interaction/tests run on nested
Xephyr `:94` only (`:0` is read-only). Nothing outside the scratch dir is
touched.

## Layers

| Layer | Tool | xmake target | What it covers |
|-------|------|--------------|----------------|
| **Unit** | GLib GTest (`g_test_*`) | `artha-unit-test` | Pure, side-effect-free logic: `wni_strcmp0` (NULL-safe case-insensitive compare) and `strip_adj_marker`. No WordNet DB, no GUI, no D-Bus. |
| **Integration** | GLib GTest + real WordNet DB | `artha-integration-test` | `wni_request_nyms()` / `wni_free()` through the public API against `/usr/share/wordnet`: known word, unknown word, `NULL` search, futile search. |
| **Behavioural (app + UI)** | Gherkin feature + Python step definitions + dependency-free runner | `tests/behavioral/run_tests.py` | Drives the real `artha` binary end-to-end on a scratch HOME / Xephyr `:94`: startup survival, preferences write, graceful exit without a display. |

## Running the tests

```sh
# configure, build, then run unit + integration tests
PATH=/usr/bin:$PATH task test

# run behavioural (app + UI) Gherkin scenarios (needs Xephyr :94)
PATH=/usr/bin:$PATH task test-behavioral
```

`task test` also builds `artha-unit-test` and `artha-integration-test`
(xmake targets added in `xmake.lua`) and is gated by `xmake-ensure`
(which reuses the pinned xmake from `~/.artha-cache/xmake-3.1.2/`).

## Test files

* `tests/unit/test_wni.c` — 12 GLib GTest unit tests
* `tests/integration/test_wni_integration.c` — 4 GTest integration tests
* `tests/behavioral/features/artha.feature` — Gherkin feature (2 scenarios)
* `tests/behavioral/steps/test_steps.py` — Python step definitions
* `tests/behavioral/run_tests.py` — dependency-free Gherkin runner
* `tests/behavioral/conftest.py` — pytest-bdd binding shim (future use)

## Verification

Run `task test` and `task test-behavioral`; all scenarios must pass before
a PR is merged to `main`.
