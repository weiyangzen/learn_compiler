# Research: sources/rustfmt/src/test/mod.rs

## Purpose
This module is the main rustfmt integration-test harness. It discovers fixture files, runs formatting sessions, compares formatted output against target files or write-mode expectations, checks idempotence, verifies configuration-test naming conventions, and exercises special paths such as coverage mode, stdin output, diff/modified output, cfg-discovered modules, and rustfmt self-formatting.

## Important APIs/Data Structures
- `TestSetting` carries the stack size used by `run_test_with` so large formatting cases run on a dedicated thread.
- `FILE_SKIP_LIST`, `is_subpath`, `is_file_skip`, and `get_test_files` implement fixture discovery and known exclusions.
- `check_files`, `format_file`, `assert_output`, and `assert_stdin_output` are the central harness helpers that call `Session::format`, collect `SourceFile` output, and diff actual text against expected text.
- `ModifiedChunk`, `DiffLine`, `Mismatch`, `OutputWriter`, `make_diff`, and `print_diff` are used to validate rustfmt's emitted write-mode artifacts.
- `read_config` and source-file annotations connect fixture paths to `Config`, `EmitMode`, `NewlineStyle`, style edition, and version-specific behavior.

## Control Flow
Tests start by initializing tracing, discovering fixture files, and then formatting each file through a `Session`. The harness swaps formatted source output out of the session, compares it with target files using `make_diff`, accumulates failures, and reports mismatches with path-specific context. Dedicated tests bypass general discovery when a behavior requires a shared session, explicit stdin text, explicit write modes, command-line config, or nightly-only self/idempotence checks.

## Dependencies
The module depends on rustfmt crate internals including `Config`, `Input`, `Session`, `SourceFile`, `FormatReport`, report formatting, and diff/write helpers. It also uses the filesystem, process spawning, environment variables, buffered IO, threads, and `rustfmt_config_proc_macro` attributes for CI/nightly gating.

## Integration Points
This is the bridge between `tests/source`, `tests/target`, `tests/coverage/source`, writemode fixtures, configuration fixtures, and the formatter library. It validates public formatting behavior through `Session::format` while also inspecting internal reports and source-file maps when needed.

## Risks
The harness is path-sensitive and relies on relative test-directory layout. Skip-list mistakes can silently omit important fixtures or duplicate coverage elsewhere. Tests that compare exact output are sensitive to newline style, target-file drift, color/output writer behavior, and platform-specific path handling, which is why there are explicit case-collision and newline controls.

## Test/Build Signals
Signal comes from Rust unit/integration tests in this module: system tests require at least 300 source fixtures, idempotence requires at least 400 target fixtures on nightly, coverage tests expect no failures, write-mode tests compare exact generated files, and self-tests assert zero formatting warnings. Failures usually appear as formatted diffs, panic messages from missing files, or nonzero warning counts.
