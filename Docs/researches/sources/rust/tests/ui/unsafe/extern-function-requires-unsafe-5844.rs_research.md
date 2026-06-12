# Research: sources/rust/tests/ui/unsafe/extern-function-requires-unsafe-5844.rs

## Purpose

`sources/rust/tests/ui/unsafe/extern-function-requires-unsafe-5844.rs` is a rustc UI test focused on unsafe operation checking, unsafe block diagnostics, and lints. It provides negative diagnostic coverage for a named regression for the source pattern named by `extern-function-requires-unsafe-5844.rs`. The file-level comments state the scenario as: https://github.com/rust-lang/rust/issues/5844

## Important APIs/Data Structures

Important declared items are `fn main`. Imports and external crate hooks are `extern crate aux_5844`. The source also exercises `unsafe operations`, `extern items or ABI declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn main`. Inline `//~` annotations expect 1 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Compiletest auxiliary build directives: `aux-build:aux-5844.rs`. Source-level dependencies include `extern crate aux_5844`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsafe/extern-function-requires-unsafe-5844.rs`. Compiletest reads the directives (`aux-build:aux-5844.rs`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsafe operation checking, unsafe block diagnostics, and lints.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic. Auxiliary crate dependencies require synchronized updates between the fixture and the consuming UI test.

## Test/Build Signals

Compiletest directives: `aux-build:aux-5844.rs`. Inline diagnostic markers: error=1. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsafe/extern-function-requires-unsafe-5844.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
