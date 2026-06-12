# Research: sources/rust/src/tools/rustfmt/src/test/mod.rs

## Purpose
Defines rustfmt's in-crate system, coverage, idempotence, stdin, modified-lines, diff, and self-formatting tests. It is a test harness rather than formatter production logic, and it drives the public formatting entry points across source fixtures and expected outputs.

## Important APIs/Data Structures
Key local structures and helpers are `TestSetting`, `IdempotentCheckError`, `CharsIgnoreNewlineRepr`, `TempFile`, `run_test_with`, `get_test_files`, `assert_output`, `assert_stdin_output`, `check_files`, `read_config`, `format_file`, `idempotent_check`, `get_config`, `handle_result`, `get_target`, and the individual `#[test]` functions. It uses `Config`, `EmitMode`, `FormatReport`, `Session`, `Input`, `OutputWriter`, `Mismatch`, and `SourceFile` from rustfmt internals.

## Control Flow
The tests discover fixture files, read per-fixture configs, format each input, compare formatted output with target files or expected streams, and report mismatches with diffs. Idempotence tests format outputs again and compare normalized newline representations. Stdin and command tests construct temporary inputs or spawn the rustfmt binary, then assert stdout, stderr, and check-mode behavior.

## Dependencies
Depends on the rustfmt crate's formatting, diff, configuration, source-file, and session APIs plus standard filesystem/process/thread IO. It also includes sibling test modules `configuration_snippet`, `mod_resolver`, and `parser`.

## Integration Points
This file is the central integration point for rustfmt fixture directories such as `tests/source`, `tests/target`, `tests/coverage`, and config fixtures. It validates that formatter changes preserve public behavior, emitted diagnostics, modified-line handling, and CLI-compatible output modes.

## Risks
Risks are brittle path assumptions, platform newline differences, fixture skip-list drift, and tests that can mask behavior when configs or expected target files are mismatched. Since it spawns binaries and touches temp files, environment variables and build layout also matter.

## Test/Build Signals
Strong signals are `cargo test -p rustfmt-nightly test::...` style test execution, rustfmt self-test success, fixture diff output being empty, and command tests returning expected stderr/stdout. Failures usually point directly at the fixture or emitted diff.
