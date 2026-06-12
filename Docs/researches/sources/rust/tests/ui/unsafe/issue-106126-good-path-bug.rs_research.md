# Research: sources/rust/tests/ui/unsafe/issue-106126-good-path-bug.rs

## Purpose

`sources/rust/tests/ui/unsafe/issue-106126-good-path-bug.rs` is a rustc UI test focused on unsafe operation checking, unsafe block diagnostics, and lints. It provides positive compile-pass coverage for a named regression for the source pattern named by `issue-106126-good-path-bug.rs`. The file-level comments state the scenario as: Regression test for #106126.

## Important APIs/Data Structures

Important declared items are `fn main`. Imports and external crate hooks are `extern crate issue_106126`. The source also exercises `unsafe operations`, `extern items or ABI declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn main`. The expected end state is successful compilation without necessarily running the binary.

## Dependencies

Compiletest auxiliary build directives: `aux-build:issue-106126.rs`. Source-level dependencies include `extern crate issue_106126`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsafe/issue-106126-good-path-bug.rs`. Compiletest reads the directives (`check-pass`, `aux-build:issue-106126.rs`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsafe operation checking, unsafe block diagnostics, and lints.

## Risks

Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic. Macro expansion can hide the original source span, so fixes must preserve diagnostics at the user-facing invocation site. Auxiliary crate dependencies require synchronized updates between the fixture and the consuming UI test.

## Test/Build Signals

Compiletest directives: `check-pass`, `aux-build:issue-106126.rs`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsafe/issue-106126-good-path-bug.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
