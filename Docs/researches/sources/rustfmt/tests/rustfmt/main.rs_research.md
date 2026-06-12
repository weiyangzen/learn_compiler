# Research: sources/rustfmt/tests/rustfmt/main.rs

## Purpose
This integration test file validates the `rustfmt` executable directly. It covers CLI config printing, inline config overrides, edition/style-edition handling, stdin/file modes, error reporting, emit modes, unstable/nightly-gated options, and environment-sensitive execution.

## Important APIs/Data Structures
- `rustfmt_with_extra(args, working_dir, envs)` launches `CARGO_BIN_EXE_rustfmt`, prepends its directory to `PATH`, and returns stdout/stderr.
- `rustfmt(args)` is the default launcher wrapper.
- `assert_that!` checks output predicates across stdout/stderr.
- Tests use `nightly_only_test` and `rustfmt_only_ci_test` for environment-gated coverage.

## Control Flow
Each test builds a command-line argument list, invokes rustfmt, and checks output text, generated files, or diagnostics. Some tests create and remove temporary config output files; others switch working directories or pass environment variables to exercise config discovery.

## Dependencies
The file depends on the built rustfmt binary, standard filesystem/process/env APIs, rustfmt config test fixtures, and proc-macro test gates.

## Integration Points
This is the CLI boundary for the formatter library. It verifies that user-facing flags map to config/session behavior and that diagnostics and generated artifacts match expectations.

## Risks
String assertions can be brittle when help text or diagnostics change. Tests can be sensitive to filesystem layout, generated-file cleanup, PATH selection, and gating differences between nightly/CI/local runs.

## Test/Build Signals
A passing integration suite indicates the rustfmt binary accepts expected options and produces stable output. Failures point to CLI regression, config discovery changes, diagnostic wording drift, or environment setup problems.
