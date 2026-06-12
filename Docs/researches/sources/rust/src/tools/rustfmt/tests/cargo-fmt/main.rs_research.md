# Research: sources/rust/src/tools/rustfmt/tests/cargo-fmt/main.rs

## Purpose
Integration tests for the `cargo fmt` wrapper, covering version/help/config output, formatting of out-of-line test modules, and line-overflow error emission.

## Important APIs/Data Structures
Uses `cargo_fmt`, an `assert_that!` macro, `Command`, environment variables such as `CARGO_FMT`, and test functions like `version`, `print_config`, `rustfmt_help`, `cargo_fmt_out_of_line_test_modules`, and `cargo_fmt_emits_error_on_line_overflow_true`.

## Control Flow
Each test invokes the cargo-fmt binary with controlled arguments and working directories, captures stdout/stderr, and asserts expected text or errors. Some tests point at fixture crates under `tests/cargo-fmt/source`.

## Dependencies
Depends on the built cargo-fmt executable, rustfmt config proc macro for CI-only tests, standard process APIs, and cargo-fmt source fixtures.

## Integration Points
Validates the CLI wrapper path from Cargo invocation into rustfmt behavior, including workspace and module traversal semantics visible to users of `cargo fmt`.

## Risks
Environment-dependent binary paths, current working directories, and exact help/version text can make these tests brittle. CLI wording changes require synchronized assertions.

## Test/Build Signals
Passing command-output assertions are the main signal. Failure stdout/stderr usually identifies the broken CLI contract.
