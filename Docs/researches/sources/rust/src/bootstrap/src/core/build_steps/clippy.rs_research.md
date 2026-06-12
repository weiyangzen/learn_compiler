# Research: sources/rust/src/bootstrap/src/core/build_steps/clippy.rs

## Purpose

This file implements bootstrap support for running Clippy over the Rust repository's in-tree standard library, compiler, codegen backend, bootstrap crate, and tools. It serves two related jobs: dogfooding in-tree Clippy against Rust's own code, and enforcing a curated CI lint policy through `x clippy ci`.

The file is intentionally limited to orchestration. It builds Clippy command-line arguments, prepares the right compiler/sysroot state through check and compile helpers, creates `Cargo` invocations for the selected package area, and records outputs using compile-step stamps. It does not implement lint logic; Clippy itself is built and invoked through bootstrap's cargo command machinery.

## Important APIs/Data Structures

- `LintConfig` stores user- and CI-selected lint levels in four vectors: `allow`, `warn`, `deny`, and `forbid`. `LintConfig::new` extracts these from `Subcommand::Clippy`, while `merge` appends another lint policy for aggregate CI steps.
- `lint_args(builder, config, ignored_rules)` constructs the tail arguments passed to cargo clippy. It handles `--fix`, `--allow-dirty`, `--allow-staged`, `--cap-lints warn`, lint-level ordering, ignored Clippy rules, and free user arguments.
- `get_clippy_rules_in_order(all_args, config)` preserves the user-specified relative ordering of `-A`, `-W`, `-D`, and `-F` rules by searching the original process arguments and sorting generated rules by their first appearance.
- `Std`, `Rustc`, and `CodegenGcc` are explicit `Step` implementations for linting library crates, compiler crates, and `compiler/rustc_codegen_gcc`.
- The `lint_any!` macro defines many similar tool-linting `Step` types, including `Bootstrap`, `BuildHelper`, `CargoMiri`, `Clippy`, `Compiletest`, `RustAnalyzer`, `Rustdoc`, `Rustfmt`, `Tidy`, and others.
- `CI` is an aggregate `Step` for `x clippy ci`. It validates that the invocation uses stage 2, then runs a hand-picked set of Clippy checks with stricter lint policies.

## Control Flow

For normal `x clippy library` or default Clippy selection, `Std::make_run` computes selected standard-library crates with `std_crates_for_run_make`, builds a `LintConfig`, and ensures `Std`. `Std::run` creates a `builder::Cargo` in `Mode::Std` and `Kind::Clippy`, configures it with `std_cargo`, emits a build message, and calls `run_cargo` with `ArtifactKeepMode::OnlyRmeta`.

For compiler linting, `Rustc::new` calls `prepare_compiler_for_check(builder, target, Mode::Rustc)` to prepare a suitable check compiler. `Rustc::run` then builds a `Mode::Rustc` cargo command, applies `rustc_cargo`, lets the prepared compiler configure cargo, adds `-p` for selected compiler crates, and runs cargo clippy against the librustc stamp while retaining only rmeta artifacts.

`CodegenGcc::run` prepares the GCC codegen backend as an in-tree tool in `Mode::Codegen`. It runs Clippy twice against `compiler/rustc_codegen_gcc`: once with default features and once with `--no-default-features`, reusing a `BuildStamp` prefix for the check.

The `lint_any!` generated steps all follow the same pattern: match a path in `should_run`, prepare a `CompilerForCheck`, create tool cargo with `prepare_tool_cargo`, configure it, build a per-tool check stamp, then call `run_cargo`.

`CI::run` is special. It requires `builder.top_stage == 2`, then manually ensures a stage-aware set of lint steps: bootstrap with `-D warnings`, std with selected correctness lints and a stage 1 compiler to avoid a wasteful stage 2 std build, rustc with selected correctness lints, and `rustc_codegen_gcc` with `-D warnings`.

## Dependencies

This file depends on compile-step helpers from `compile.rs`: `std_cargo`, `rustc_cargo`, `run_cargo`, `ArtifactKeepMode`, and `std_crates_for_run_make`. It uses `prepare_compiler_for_check` and `CompilerForCheck` from the check build step to make Clippy-capable compilers without duplicating sysroot setup. It also uses `prepare_tool_cargo` and `SourceType` from the tool build step to lint in-tree tools.

Other bootstrap dependencies include `Builder`, `ShouldRun`, `RunConfig`, `Step`, `StepMetadata`, `Kind`, `Mode`, `Alias`, `Compiler`, `TargetSelection`, `Subcommand`, and `BuildStamp`. The only direct process-exit dependency is `build_helper::exit` for rejecting invalid `x clippy ci` stage usage.

## Integration Points

The file integrates with bootstrap command dispatch through `Step::should_run`, `Step::make_run`, and `StepMetadata::clippy`. It maps aliases and paths such as `library`, `compiler`, `rustc_codegen_gcc`, `src/tools/clippy`, and `ci` into executable bootstrap steps.

It integrates with cargo through `builder::Cargo`, `std_cargo`, `rustc_cargo`, and `prepare_tool_cargo`, but it delegates cargo execution and artifact tracking to `compile::run_cargo`. It integrates with the check pipeline through `prepare_compiler_for_check`, allowing Clippy to run with a compiler and std state close to check builds.

`CI` integrates policy with build staging: it deliberately mixes stage 1 and stage 2 compiler usage to lint the intended sources without building unnecessary artifacts.

## Risks

Lint rule ordering is fragile because `get_clippy_rules_in_order` reconstructs ordering from raw process arguments, including both combined forms like `-Dclippy::x` and values alone. Any CLI parsing change that transforms, normalizes, or aliases these arguments could alter lint precedence.

The `--fix` path suppresses tests and benches for practical reasons. That avoids known libtest/sysroot issues, but it means fix mode covers less surface than ordinary Clippy mode.

The broad `lint_any!` macro keeps many tool steps consistent, but makes per-tool behavior harder to customize. A tool with unusual feature, sysroot, or private-compiler requirements may need to break out of the macro.

`CI::run` hardcodes lint policy and stage assumptions. It exits if not run at stage 2, and its optimizations depend on current bootstrap staging behavior. Changes to stage layout, in-tree Clippy build behavior, or `download-rustc` interactions could require policy and compiler-selection updates.

`CodegenGcc::run` reuses a single check stamp prefix for two Clippy invocations with different feature sets. That is intentional for check output reuse, but any future stamp semantics that assume one invocation per stamp would need careful review.

## Test/Build Signals

Primary build signals are successful `x clippy` invocations for library, compiler, tools, and `x clippy ci --stage 2`. The cargo runs write or reuse build stamps through `run_cargo`, mostly keeping only `.rmeta` outputs as check artifacts.

Failure signals include nonzero cargo status from `run_cargo`, an immediate error from `x clippy ci` when `builder.top_stage != 2`, missing or misconfigured prepared compilers from `prepare_compiler_for_check`, and unexpected lint policy changes caused by argument ordering.

Useful targeted validation would include `x clippy library`, `x clippy compiler`, `x clippy src/tools/clippy`, `x clippy rustc_codegen_gcc`, and `x clippy ci --stage 2` under the intended bootstrap configuration.
