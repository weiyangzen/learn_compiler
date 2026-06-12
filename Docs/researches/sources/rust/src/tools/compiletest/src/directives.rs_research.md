# Research: sources/rust/src/tools/compiletest/src/directives.rs

## Purpose

`directives.rs` is the central compiletest directive coordinator. It defines the early and full test-property models, wires directive parsing into test collection, handles ignore/only/needs decisions, parses versions and editions, and provides common helpers for name-only and name-value directive syntax.

## Important APIs and Data Structures

- `DirectivesCache` precomputes `cfg::PreparedConditions` and `CachedNeedsConditions` so every test file does not repeat expensive target and toolchain probes.
- `EarlyProps` currently records `revisions`, the directive data needed before full test construction.
- `TestProps` is the complete per-test directive result consumed by runtest code: flags, env vars, aux crates, pass/fail mode, normalization rules, rustfix behavior, incremental settings, FileCheck settings, minicore settings, and annotation requirements.
- `do_early_directives_check()`, `check_directive()`, and `iter_directives()` are key scanning helpers.
- `make_test_description()` builds `CollectedTestDesc` with ignore state and `ShouldFail`.
- Version helpers include `extract_llvm_version()`, `extract_llvm_version_from_binary()`, and `extract_version_range()`.

## Control Flow

Test discovery creates `FileDirectives`, runs `do_early_directives_check()`, then uses `EarlyProps::from_file_directives()` to find revisions. Later, `make_test_description()` scans the same directives to apply `ignore-*`, `only-*`, `needs-*`, backend, debugger, LLVM, and `should-fail` behavior. Full `TestProps` are loaded by `TestProps::from_file()` or `from_aux_file()`, which iterate applicable directives and dispatch through `DIRECTIVE_HANDLERS_MAP`.

`iter_directives()` injects implied directives for selected modes before file directives: coverage-run gets profiler and cross-compile constraints, codegen tests can get implied `needs-target-std`, and parallel-frontend UI tests get line-wise output comparison.

## Dependencies

This file depends on `common::Config`, `TestMode`, `PassFailMode`, debugger/version helpers, the directive submodules, `edition`, `errors::ErrorKind`, executor description types, `camino`, `semver`, filesystem/environment APIs, subprocess execution, and tracing macros.

## Integration Points

`lib.rs` calls early checks and `make_test_description()` during collection. Runtest modules consume `TestProps` to build rustc/rustdoc commands, run binaries, compare output, and apply rustfix. `directive_names.rs` supplies known-name diagnostics, while `handlers.rs` owns most property mutation.

## Risks

Directive parsing uses panics for malformed input, so wording and location quality matter. Implied directives affect whole suites and can silently change skip behavior. Revision parsing forbids some names to avoid `cfg` and FileCheck ambiguity. `expand_variables()` resolves paths and can assert on missing sysroot source links. Version parsing accepts shortened LLVM versions but panics on malformed components.

## Test and Build Signals

The strongest signals are the unit tests in `directives/tests.rs`, especially revision validation, edition ranges, LLVM ranges, ignore/only target matching, implied `needs-target-std`, and known directive checks. Build signals include successful compiletest build across all modes and stable suite collection without poisoned directive errors.
