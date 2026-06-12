# Research: sources/rust/src/bootstrap/src/core/builder/cli_paths/tests.rs

## Purpose

This file provides snapshot tests for bootstrap's command-line path-to-step behavior. It renders which top-level steps would run for representative `x.py` command lines and compares that rendered output against `insta` snapshots.

The tests are behavioral guardrails for `cli_paths.rs`, `ShouldRun`, `PathSet`, step registration in `Builder::get_step_descriptions`, default step behavior, skip/include-default-path interactions, suite path handling, and aliases such as `compiler`, `library`, `tests`, `ui`, and tool names.

## Important APIs/Data Structures

`render_steps_for_cli_args(args_str: &str) -> String` is the main helper. It parses a compact string like `"test ui"`, builds a test config through `TestCtx`, constructs `Build` and `Builder`, installs a logging callback into `builder.log_cli_step_for_tests`, calls `builder.execute_cli()`, and returns the accumulated log output.

The logging callback receives `StepDescription`, path sets, and targets. It strips the common `bootstrap::core::build_steps::` prefix from step names, writes the `Kind`, normalized targets, and debug-rendered path sets into a mutex-protected string. Backslashes are normalized to forward slashes to reduce Windows snapshot drift.

`snapshot_test_inner` configures `insta` so snapshot filenames use just the local test name, then asserts the rendered output.

`no_unused_snapshots_inner` scans `src/core/builder/cli_paths/snapshots` with `walkdir` and fails if it finds `.snap` files with no corresponding test name.

`declare_tests!` generates one `#[test]` per listed command string and also generates the unused-snapshot guard test.

## Control Flow

Each generated test calls `snapshot_test_inner(name, args)`. The helper renders the steps, then `insta::assert_snapshot!` compares the output to the named snapshot.

Rendering splits the argument string into a subcommand kind and remaining CLI args. It uses a fixed host triple of `x86_64-unknown-linux-gnu` and fixed target triple of `aarch64-unknown-linux-gnu`, sets `--ci=false` to avoid CI-only default inconsistency, injects the remaining args, and constructs bootstrap config through `TestCtx`.

Before executing CLI matching, it sets `build.config.nodejs = Some("node")` so rustdoc-related defaults do not vary based on local Node.js discovery. The logging hook causes `StepDescription::maybe_run` to record selected steps and return before running real build logic.

The declared tests cover default invocations for many subcommands plus targeted invocations such as `build compiler`, `check compiletest --include-default-paths`, `test coverage`, `test tests/ui`, and skip combinations.

## Dependencies

The file depends on `Build`, `Builder`, `StepDescription`, and `match_paths_to_steps_and_run` behavior indirectly through `Builder::execute_cli`. It uses `TestCtx` from bootstrap test utilities to create a controlled config.

It uses `insta` for snapshots, `walkdir` for snapshot directory scanning, `Arc<Mutex<String>>` for sharing the rendered buffer with the logging closure, and standard collections for known/unexpected snapshot names.

The snapshot directory path is hard-coded as `src/core/builder/cli_paths/snapshots`, so tests assume they run from the bootstrap crate context where that relative path is valid.

## Integration Points

This test module is compiled under `#[cfg(test)]` from `cli_paths.rs`. It validates the integration of command parsing, `Builder::new`, step descriptions, `ShouldRun` rules, path matching, skip/include-default behavior, target selection, and logging in `StepDescription::maybe_run`.

The generated test list should stay in sync with snapshot files. The test comments document blessing paths: `INSTA_UPDATE=always ./x test bootstrap`, `./x test bootstrap --bless`, or following bootstrap README instructions for `cargo-insta`.

Because the renderer exercises `Builder::execute_cli`, changes outside `cli_paths.rs` can affect snapshots when step registration, default-step predicates, aliases, targets, or path set debug output changes.

## Risks

These tests intentionally capture current behavior, including behavior marked by comments as undesirable. Fixing a known issue may require re-blessing snapshots rather than preserving old output.

The helper uses `split_ascii_whitespace`, so it does not model quoted path arguments or whitespace inside arguments. That is acceptable for the listed test cases but not a general CLI parser.

Environment and configuration are partly synthetic. Fixed host/target triples, forced `--ci=false`, and forced Node.js make tests deterministic, but they may miss platform-specific behavior.

The snapshot cleanup helper uses a hard-coded relative snapshot directory. Moving the module or running tests from an unexpected working directory can break the cleanup test independently of path matching logic.

The logging format depends on `Debug` implementations for `PathSet` and related types. Cosmetic debug changes can cause snapshot churn even when behavior is unchanged.

## Test/Build Signals

Passing `x test bootstrap` is the main signal for this file. Snapshot diffs show exactly which steps, targets, and path sets changed for a given command.

The `no_unused_snapshots` test catches stale snapshot files after renaming or removing generated tests.

High-value cases in the declared list include broad defaults (`build`, `check`, `test`, `doc`, `dist`), aliases (`compiler`, `library`, `rustdoc`, `ui`, `tests`), suite paths (`tests/ui`), skip options, include-default paths, and rustdoc/librustdoc distinctions.
