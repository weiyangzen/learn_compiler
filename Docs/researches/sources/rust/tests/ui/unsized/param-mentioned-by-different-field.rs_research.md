# Research: sources/rust/tests/ui/unsized/param-mentioned-by-different-field.rs

## Purpose

`sources/rust/tests/ui/unsized/param-mentioned-by-different-field.rs` is a rustc UI test focused on DST, Sized bounds, unsizing, and unsized type diagnostics. It provides negative diagnostic coverage for the source pattern named by `param-mentioned-by-different-field.rs`. The file-level comments state the scenario as: We must not allow this with our current setup as `T` is mentioned both in the tail of `Foo` and by another field.

## Important APIs/Data Structures

Important declared items are `struct Foo`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises ``?Sized` bounds`, ``Sized` bounds`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct Foo`, `fn main`. Runtime validation uses 1 assertion expression(s). Inline `//~` annotations expect 1 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsized/param-mentioned-by-different-field.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for DST, Sized bounds, unsizing, and unsized type diagnostics.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=1. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsized/param-mentioned-by-different-field.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
