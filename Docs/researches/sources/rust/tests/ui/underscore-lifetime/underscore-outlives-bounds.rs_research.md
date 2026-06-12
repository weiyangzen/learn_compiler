# Research: sources/rust/tests/ui/underscore-lifetime/underscore-outlives-bounds.rs

## Purpose

`sources/rust/tests/ui/underscore-lifetime/underscore-outlives-bounds.rs` is a rustc UI test focused on underscore lifetime parsing, elision, and diagnostics. It provides negative diagnostic coverage for the source pattern named by `underscore-outlives-bounds.rs`. The file-level comments state the scenario as: Regression test to check that `'b: '_` gets an error, because it's basically useless. #54902

## Important APIs/Data Structures

Important declared items are `trait Foo`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `underscore lifetimes`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `trait Foo`, `fn main`. Inline `//~` annotations expect 1 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/underscore-lifetime/underscore-outlives-bounds.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for underscore lifetime parsing, elision, and diagnostics.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=1. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/underscore-lifetime/underscore-outlives-bounds.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
