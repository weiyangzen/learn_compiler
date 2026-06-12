# Research: sources/rust/src/bootstrap/src/core/builder/mod.rs

## Purpose

This file defines the core bootstrap builder abstraction. It describes build steps, maps subcommands to step descriptions, matches command-line paths through `cli_paths`, runs steps with dependency caching and cycle detection, and exposes helper methods for staged compilers, sysroots, rustc/rustdoc/Cargo commands, library paths, docs, submodules, and browser opening.

It is the central orchestration point for Rust bootstrap work. Build-step modules implement the `Step` trait, register with `Builder::get_step_descriptions`, and call `Builder::ensure` to build dependencies. The builder coordinates target/host iteration, skip rules, default steps, stage selection, and command execution context.

## Important APIs/Data Structures

`Builder<'a>` holds a borrowed `Build`, top-level stage, current `Kind`, cache, dependency stack, dependency timing accumulator, CLI paths, submodule path cache, and an optional test-only CLI step logger.

`Step` is the trait implemented by bootstrap work units. It requires `Clone`, `Debug`, `PartialEq`, `Eq`, and `Hash`, declares an `Output`, optional `IS_HOST`, `should_run`, optional `is_default_step`, required `run`, optional `make_run`, and optional metadata.

`StepMetadata` records executed-step metadata for testing/tracing: name, kind, target, optional compiler, explicit stage, and opaque metadata. `get_stage` derives a stage from explicit stage or built-by compiler.

`RunConfig` is passed to `Step::make_run` and carries `builder`, selected `target`, and matching `PathSet`s. It provides `build_triple`, `cargo_crates_in_set`, and `make_run_crates`.

`Alias` names high-level crate groups (`Library`, `Compiler`). `crate_description` formats selected crate names for diagnostics.

`StepDescription` stores the erased metadata and function pointers for a concrete `Step`: host/target behavior, `should_run`, default predicate, `make_run`, type name, and `Kind`. `maybe_run` filters skips, chooses host or target lists, supports test logging, and dispatches `make_run`.

`TaskPath` and `PathSet` model selectable paths. `PathSet::Set` holds one or more aliases/paths that select the same unit of work; `PathSet::Suite` handles test suite directory/file matching. Matching uses suffix and prefix semantics plus `Kind`.

`ShouldRun` is the registration builder that steps use to declare paths, aliases, crate dependencies, selectors, suite paths, or `never`.

`Kind` enumerates bootstrap subcommands such as `Build`, `Check`, `Clippy`, `Fix`, `Test`, `Doc`, `Clean`, `Dist`, `Install`, `Run`, `Setup`, `Vendor`, and `Perf`. It provides CLI strings and descriptions.

`Libdir` is an internal `Step` that prepares and returns the rustlib directory for a compiler/target pair.

## Control Flow

`Builder::new` converts the parsed `Subcommand` in config into a `Kind` and a path list, then delegates to `new_internal`. `execute_cli` obtains step descriptions for the current kind and calls `run_step_descriptions`, which delegates path matching and top-level step dispatch to `cli_paths::match_paths_to_steps_and_run`.

`get_step_descriptions` is the step registry. It uses a local `describe!` macro to build `StepDescription` values for each `Kind`. The order of entries matters because it influences default execution and path matching order before `cli_paths` applies CLI-order sorting.

When a top-level step is selected, `StepDescription::maybe_run` removes skipped path sets, selects `builder.hosts` for host steps or `builder.targets` for target steps, optionally logs for snapshot tests, and calls the concrete `make_run` once per selected target.

Step implementations call `builder.ensure(step)` for dependencies. `ensure` checks for cycles in the current stack, returns cached output when present, records tracing/metrics when compiled in, pushes the step, runs `Step::run`, measures exclusive time by subtracting dependency time, pops and verifies the stack, caches the output, and returns it.

Helper methods such as `compiler`, `compiler_for_std`, `compiler_for`, `std`, `sysroot`, `rustc`, `rustdoc_for_compiler`, `cargo_miri_cmd`, `cargo_clippy_cmd`, and `rustdoc_cmd` are higher-level dependency/command builders layered on top of `ensure`.

## Dependencies

This file depends on many bootstrap build-step modules: `check`, `clean`, `clippy`, `compile`, `dist`, `doc`, `gcc`, `install`, `llvm`, `run`, `setup`, `test`, `tool`, and `vendor`. The registry names concrete step types from those modules.

It imports configuration and command types including `Subcommand`, `DryRun`, `TargetSelection`, `BootstrapCommand`, `ExecutionContext`, `command`, `BuildStamp`, `Cache`, helper functions for dylib/linker paths, and root crate types `Build`, `Crate`, and `Compiler`.

It depends on `cli_paths::CLIStepPath` for mutation during path matching and delegates CLI path execution to the sibling `cli_paths` module. It also re-exports `Cargo` and `cargo_profile_var` from `cargo.rs`.

Optional integrations include `tracing` spans/step graph registration and `build-metrics` hooks. External crates used directly include `clap::ValueEnum` and `opener`.

## Integration Points

Every build-step module integrates through the `Step` trait and `Builder::get_step_descriptions`. Adding a user-invocable step requires implementing `should_run`, usually `make_run`, and registering it in the appropriate `Kind` list.

`cli_paths.rs` integrates with `StepDescription`, `ShouldRun`, and `PathSet` to turn user paths into step runs. `cli_paths/tests.rs` uses the test logging hook in `Builder` and `StepDescription::maybe_run`.

`cargo.rs` integrates through the re-exported `Cargo`, `Builder::bare_cargo`, and `Builder::cargo` implementations. This file supplies many path and command helper methods that cargo configuration needs.

The compiler/sysroot helpers integrate with `compile::Assemble`, `compile::Std`, `compile::StdLink`, `compile::Sysroot`, `tool::Rustdoc`, `tool::Miri`, `tool::CargoMiri`, `tool::Clippy`, `tool::CargoClippy`, and `llvm::Llvm`.

The dynamic-library helper methods integrate with command execution so staged tools can find the compiler libraries they were linked against.

## Risks

The step registry is high impact. Missing registration means a new step cannot be invoked from `x.py`; changing order can alter default behavior, path matching, or snapshot output.

`PathSet` prefix/suffix matching is intentionally broad for compatibility. New aliases or paths can accidentally overlap with existing selectors, especially if real directories and aliases share names.

`Builder::ensure` enforces caching by `Step` equality and hash. Step types must include all behavior-affecting fields in equality/hash implementations or cached outputs can be reused incorrectly.

The staged compiler helpers encode subtle bootstrap policy. `compiler_for_std`, `compiler_for`, `std`, snapshot handling, uplift logic, and sysroot linking have side effects; wrong stage selection can cause wasteful builds or invalid artifacts.

Skip/default behavior happens at the `PathSet` level. A path set with multiple selectors can be entirely removed if any skip matches, so grouping selectors must be done carefully.

Some helpers are platform-sensitive, including libdir selection, dylib path insertion, Clippy/Miri command setup, `open_in_browser`, and LLVM config discovery. The `llvm_config` method explicitly warns that it returns host LLVM config.

## Test/Build Signals

The `cli_paths/tests.rs` snapshot suite is the clearest test signal for command-to-step mapping, default selection, skip handling, and registration changes.

Build signals include successful `x.py build`, `x.py check`, `x.py test`, `x.py doc`, `x.py dist`, and targeted path invocations. Cycle detection failures in `ensure`, unexpected cache reuse, missing sysroot paths, or wrong host/target iteration indicate builder-level issues.

Tracing or timing output can validate step execution order and dependency timing when enabled. `ensure_if_default` and `was_invoked_explicitly` behavior is indirectly tested by steps that conditionally build dependencies or open documentation.

For changes in compiler/sysroot helpers, cross-compilation, stage0/stage1/stage2 builds, local rebuilds, Clippy, Miri, rustdoc, and LLVM-enabled builds provide the strongest coverage.
