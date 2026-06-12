# Research: sources/rust/src/tools/compiletest/src/runtest/coverage.rs

## Purpose
This module implements coverage-map and coverage-run test modes. It verifies embedded coverage mappings through `coverage-dump` and verifies executed coverage reports through `llvm-profdata` and `llvm-cov`.

## Important APIs/Data Structures
- `coverage_dump_path` retrieves the configured `coverage-dump` tool path.
- `run_coverage_map_test` compiles to LLVM IR, runs `coverage-dump`, normalizes stdout, and compares `.coverage-map`.
- `run_coverage_run_test` compiles and executes an instrumented test, merges `.profraw` data, runs `llvm-cov show`, normalizes the report, and compares `.coverage`.
- `run_doctests_for_coverage` adds rustdoc doctest profraw files and persisted doctest binaries for the rustdoc coverage suite.
- `normalize_coverage_output`, `anonymize_coverage_line_numbers`, `sort_coverage_file_sections`, and `sort_coverage_subviews` stabilize report output.

## Control Flow
Coverage-map tests compile to IR and pipe the IR path into `coverage-dump`. Coverage-run tests compile normally, remove stale `default.profraw`/`default.profdata`, execute with `LLVM_PROFILE_FILE`, optionally run doctests, merge raw profiles, and invoke `llvm-cov show` with demangling through `coverage-dump --demangle`. The normalized report is compared against expected output through the shared compare/bless path.

## Dependencies
The module depends on `camino`, `glob`, `std::process::Command`, `static_regex`, and compiletest constants `UI_COVERAGE` and `UI_COVERAGE_MAP`. External tools include `coverage-dump`, `llvm-profdata`, `llvm-cov`, rustdoc, and persisted doctest executables.

## Integration Points
It is dispatched by `TestMode::CoverageMap` and `TestMode::CoverageRun`. `make_compile_args` adds `-Cinstrument-coverage`, optimization defaults, and profiler-runtime behavior for these modes. Rustdoc coverage integrates with `TestSuite::CoverageRunRustdoc`.

## Risks
- Coverage output order is implementation-dependent, so sorting file sections and subviews must match LLVM output shape.
- Missing extra trailing blank lines or unexpected subview layout become fatal normalization errors.
- Doctest binary discovery uses glob and extension heuristics that may need updates for new platforms.
- Stale profile files are explicitly removed; failures here can cause cross-run contamination.

## Test/Build Signals
Passing coverage-map tests require successful rustc, successful `coverage-dump`, and matching `.coverage-map`. Passing coverage-run tests require successful execution, successful profile merge, successful `llvm-cov show`, and matching normalized `.coverage`.
