# Research: sources/rust/src/bootstrap/src/core/build_steps/toolstate.rs

## Purpose

This file implements Rust bootstrap's toolstate policy checks and persistence. Toolstate records whether selected external or auxiliary tools build and test successfully, then CI can enforce that important tools are not silently broken.

The main user-visible entry is the `check-tools` alias implemented by `ToolStateCheck`.

## Important APIs and Data Structures

- `ToolState` is a serializable enum with ordered states: `BuildFail = 0`, `TestFail = 1`, and `TestPass = 2`. It is serialized with kebab-case names and displayed as `build-fail`, `test-fail`, or `test-pass`.
- `ToolstateData` is `HashMap<Box<str>, ToolState>`.
- `STABLE_TOOLS` lists tools/docs that must test-pass on beta/stable: book, nomicon, reference, rust-by-example, and edition-guide.
- `NIGHTLY_TOOLS` lists tools/docs permitted to fail on beta/stable, currently embedded-book, but still expected to have a recorded state.
- `ToolStateCheck` is the bootstrap `Step` selected by alias `check-tools`.
- `Builder::toolstates` reads the saved JSON toolstate file or returns an empty map.
- `Builder::save_toolstate` updates the saved JSON file immediately, unless dry-run, no save path, or excluded tools `clippy-driver` and `rustfmt`.
- `RepoState` models entries in the toolstate repo's `_data/latest.json` and selects the current platform state.

## Control Flow

`ToolStateCheck::run` exits early in dry-run mode. Otherwise it computes whether the build is nightly and whether the current date is in beta promotion week, reads current toolstates, and verifies all stable/nightly tools were recorded.

It then calls `check_changed_files`, which runs `git diff --name-status HEAD HEAD^` and detects modified submodule paths for stable and nightly tools. If a PR changed a tracked submodule, that tool must be `TestPass`; otherwise `print_error` exits with status 3 and guidance.

Next it checks out the toolstate repository into `rust-toolstate`, reads old state from `_data/latest.json`, and enforces policy:

1. On beta/stable, stable tools must be `TestPass`.
2. On nightly during beta week, stable tools may not regress compared with the latest toolstate repo state.
3. Outside these cases, non-pass stable tools may be warned about but are handled by later publishing jobs.

If errors occurred, it exits. On nightly with `TOOLSTATE_PUBLISH` set, it commits current results into the toolstate repo history.

Publishing flow configures git credentials if `TOOLSTATE_REPO_ACCESS_TOKEN` is set, clones the repo, inserts a new history row containing the current Rust commit and serialized toolstate JSON, commits, pushes, and retries failed pushes by fetching and hard-resetting the temporary clone.

## Dependencies

- `serde_derive` and `serde_json` for JSON serialization/deserialization.
- `std::fs`, `std::io::Seek`, environment variables, paths, formatting, and system time.
- `crate::core::builder::{Builder, RunConfig, ShouldRun, Step}` for bootstrap integration.
- `crate::utils::helpers::{git, t}` for git commands and error handling.
- Environment variables: `TOOLSTATE_REPO`, `TOOLSTATE_REPO_ACCESS_TOKEN`, `TOOLSTATE_PUBLISH`, and `HOME`.
- External git command and the `rust-lang-nursery/rust-toolstate` repository by default.

## Integration Points

- Tool builds and tests in `tool.rs` and `test.rs` call `builder.save_toolstate` to persist status.
- External book tests in `test.rs` save `TestPass` or `TestFail` after running rustbook/mdbook tests.
- CI checktools workflows are expected to run tests with `save-toolstates` enabled and then invoke `x.py test check-tools`.
- The toolstate repo stores historical results under `history/<os>.tsv` and current baseline data under `_data/latest.json`.
- `check_changed_files` assumes the current checkout has `HEAD` and `HEAD^`, and that modified submodules appear as `M` lines ending in the submodule path.

## Risks

- Missing toolstate records are fatal for all tools listed in `STABLE_TOOLS` and `NIGHTLY_TOOLS`.
- The date calculation for beta week is based on days since Unix epoch modulo a fixed 42-day cycle; policy depends on that schedule remaining aligned with release promotion timing.
- The PR changed-submodule detection only checks `git diff HEAD HEAD^` and modified entries ending with the submodule path, so unusual merge histories or status shapes may affect detection.
- Publishing mutates global git config and writes `~/.git-credentials` when a token is present.
- `commit_toolstate_change` uses `git reset --hard` inside the temporary toolstate clone during retry; safe for that clone but destructive within `rust-toolstate`.
- `OS` only supports linux/windows publishing; other OSes have `None` and publishing paths call `expect`.
- `save_toolstate` rewrites the full JSON file on each update, so concurrent writers would race if introduced.

## Test and Build Signals

- `x.py test check-tools` is the main check signal.
- A valid run requires the configured save-toolstates JSON file to contain records for every listed stable/nightly tool.
- On beta/stable, any stable tool not in `TestPass` causes an error.
- During beta week on nightly, a stable tool state lower than the old repo state causes an error.
- If a tracked submodule changed in the previous commit and its state is not `TestPass`, the command exits with status 3.
- Publishing success is indicated by a successful commit or no-op commit plus successful push to the toolstate repo history.
