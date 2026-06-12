# Research: sources/rust/src/bootstrap/src/core/builder/tests.rs

## Purpose

This file is the bootstrap builder's high-level regression suite. It verifies how command-line paths, stages, host/target triples, skip rules, downloaded artifacts, and subcommands resolve into `Builder` step execution. Most of the file is snapshot coverage for the step graph produced by `x build`, `x check`, `x test`, `x doc`, `x dist`, `x install`, `x clippy`, and `x run`.

The tests do not perform full Rust builds. They construct test `Config` values with `TestCtx` and `ConfigBuilder`, run `Builder::run_step_descriptions`, then inspect the `Cache` of executed step metadata. This makes the file a contract for bootstrap planning behavior rather than for compiler output.

## Important APIs and Data Structures

- `configure` and `configure_with_args` create `Config` instances using `TestCtx::new()`, selected subcommands, explicit command arguments, hosts, and targets.
- `run_build` creates `Build` and `Builder`, obtains step descriptions for the current command kind through `Builder::get_step_descriptions`, runs them against selected paths, and returns the builder `Cache`.
- `check_cli` validates that CLI path lists can be parsed and resolved without panicking.
- `std!`, `doc_std!`, and `rustc!` macros build expected `compile::Std`, `doc::Std`, and `compile::Rustc` step values for assertions.
- `ExecutedSteps` wraps `Vec<ExecutedStep>` and provides `render`, exact containment checks, fuzzy containment checks, negative checks, and predicate-based absence checks.
- `RenderConfig` controls test snapshot rendering, especially whether the real host triple is normalized to `<host>`.
- `StepMetadata` is the central comparison payload. Tests compare kind, name, stage, target, builder compiler, and optional metadata text.
- `fuzzy_metadata_eq` intentionally ignores stage and `built_by` for tests that need to prove a step class is present without depending on full staging details.

## Control Flow

The initial tests validate path handling and builder edge cases: valid and invalid CLI paths, `PathSet::intersection_removing_matches`, parent/subpath matching, `PATH_REMAP` coverage, and `x test compiler` resolving to compiler crate tests instead of codegen backend tests.

The `download-rustc` tests create synthetic git histories through `GitCtx`, prepare a checkout that resembles rustc, and verify `rust.download-rustc = "if-unchanged"` invalidation behavior. Compiler changes invalidate CI rustc reuse; library and tool changes are allowed in the covered cases.

The `dist` and `sysroot_target_dirs` modules isolate smaller concerns: LLVM output directory selection when using CI LLVM, and sysroot target library/bin path construction.

The large `snapshot` module drives most coverage. It configures `ConfigBuilder` instances, runs builder planning, renders significant `StepMetadata` records, and compares the output using `insta::assert_snapshot!`. It covers default builds, cross compilation, explicit stage behavior, full bootstrap, LLD and bitcode linker steps, library aliases, Cargo/Miri/tool paths, distribution package composition, documentation, checks, tests, clippy, install flows, and run-time Miri behavior.

At the bottom, helper implementations convert `ConfigBuilder` into a `Cache`, extract executed steps, and render metadata into compact text like `[build] rustc 0 <host> -> rustc 1 <host>`.

## Dependencies

The file depends directly on bootstrap internals imported via `super::*`, including `Build`, `Builder`, `Cache`, `Compiler`, `Kind`, `PathSet`, `CLIStepPath`, `Step`, `StepDescription`, `StepMetadata`, `TargetSelection`, and build-step modules such as `compile`, `dist`, `doc`, `test`, and `tool`.

It also uses:

- `crate::core::config::Config` and `crate::Flags` for configuration state.
- `crate::core::builder::cli_paths::PATH_REMAP` for path alias coverage.
- `crate::utils::cache::ExecutedStep` for execution inspection.
- `crate::utils::helpers::{get_host_target, exe}` for platform-normalized paths and target naming.
- `crate::utils::tests::{ConfigBuilder, TestCtx}` for controlled test configuration.
- `crate::utils::tests::git::{git_test, GitCtx}` and `build_helper::stage0_parser::parse_stage0_file` for synthetic git tests.
- `llvm::prebuilt_llvm_config` and `DocumentationFormat` for LLVM and doc-specific assertions.
- `insta` and `pretty_assertions` for snapshot and diff-friendly assertions.

## Integration Points

The file is tightly coupled to the builder step registry and path resolution layer. Any new bootstrap step, path alias, subcommand behavior, stage default, or host/target planning rule may require updates here.

`PATH_REMAP` integration is explicit: one test verifies remapped paths exist in the checkout, and another checks that top-level `tests` subdirectories are represented in the remap list.

`ConfigBuilder` and `TestCtx` are the bridge to the config parser. Many snapshots use `--set` overrides and command flags, so config changes can surface as builder snapshot changes even when builder code is unchanged.

The CI artifact logic is indirectly integrated by tests for `download-rustc`, `prebuilt_llvm_config`, `llvm_out`, and CI LLVM path naming.

## Risks

Snapshot brittleness is the main risk. The snapshots encode exact ordering and rendered names for many steps, so intentional planner changes can cause broad failures that must be audited rather than blindly blessed.

The rendering helpers filter to steps with metadata. A step without metadata is invisible to snapshots, so new behavior may need metadata support before this suite can assert it.

Normalization hides the real host triple in most snapshots. This improves portability but can mask platform-specific path or target behavior unless tests opt out with `RenderConfig { normalize_host: false }`.

Some tests depend on synthetic target triples and local filesystem presence. `validate_path_remap` and missing-path checks can fail after source tree reorganizations even if builder logic is otherwise correct.

The `download-rustc` git tests depend on assumptions about merge bot metadata and allowed paths. Changes to `RUSTC_IF_UNCHANGED_ALLOWED_PATHS` or git freshness semantics should be reviewed with these tests.

## Test and Build Signals

Primary signal comes from running bootstrap's Rust tests for the builder module, typically through the bootstrap test harness or the relevant cargo test target for `src/bootstrap`.

Important failure modes include snapshot diffs from `insta`, panics in stage-zero invalid cases, path remap assertions, and unexpected presence or absence of `StepMetadata` in `ExecutedSteps`.

When behavior changes intentionally, snapshot updates should be reviewed for semantic correctness: stage transitions, host/target expansion, extra tool builds, omitted docs, skip handling, and distribution package composition are all meaningful outputs.

