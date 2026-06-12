# Research: sources/rust/tests/ui/typeck/sugg-swap-equality-in-macro-issue-139050.rs

## Purpose

`sources/rust/tests/ui/typeck/sugg-swap-equality-in-macro-issue-139050.rs` is a rustc UI test focused on type checking and diagnostic recovery. It provides negative diagnostic coverage for a named regression for the source pattern named by `sugg-swap-equality-in-macro-issue-139050.rs`. The file-level comments state the scenario as: if we use lhs == rhs in a macro, we should not suggest to swap the equality because the origin span of lhs and rhs can not be found. See issue #139050

## Important APIs/Data Structures

Important declared items are `macro_rules! eq_local`, `fn foo`, `fn main`. Imports and external crate hooks are `extern crate ext`, `std::fmt::Debug`. The source also exercises `extern items or ABI declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `macro_rules! eq_local`, `fn foo`, `fn main`. Inline `//~` annotations expect 3 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Compiletest auxiliary build directives: `aux-build:extern-macro-issue-139050.rs`. Source-level dependencies include `extern crate ext`, `std::fmt::Debug`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/typeck/sugg-swap-equality-in-macro-issue-139050.rs`. Compiletest reads the directives (`aux-build:extern-macro-issue-139050.rs`, `aux-crate:ext=extern-macro-issue-139050.rs`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for type checking and diagnostic recovery.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Macro expansion can hide the original source span, so fixes must preserve diagnostics at the user-facing invocation site. Auxiliary crate dependencies require synchronized updates between the fixture and the consuming UI test.

## Test/Build Signals

Compiletest directives: `aux-build:extern-macro-issue-139050.rs`, `aux-crate:ext=extern-macro-issue-139050.rs`. Inline diagnostic markers: error=3. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/typeck/sugg-swap-equality-in-macro-issue-139050.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
