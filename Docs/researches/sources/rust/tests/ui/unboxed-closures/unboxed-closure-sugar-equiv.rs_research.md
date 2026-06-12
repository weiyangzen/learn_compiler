# Research: sources/rust/tests/ui/unboxed-closures/unboxed-closure-sugar-equiv.rs

## Purpose

`sources/rust/tests/ui/unboxed-closures/unboxed-closure-sugar-equiv.rs` is a rustc UI test focused on closure trait lowering, call sugar, and closure kind inference. It provides negative diagnostic coverage for the source pattern named by `unboxed-closure-sugar-equiv.rs`. The file-level comments state the scenario as: Test that the unboxed closure sugar can be used with an arbitrary struct type and that it is equivalent to the same syntax using angle brackets. This test covers only simple types and in particular doesn't test bound regions.

## Important APIs/Data Structures

Important declared items are `trait Foo`, `type Output`, `fn dummy`, `trait Eq`, `fn eq`, `fn test`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `trait objects`, ``?Sized` bounds`, ``Sized` bounds`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `trait Foo`, `type Output`, `fn dummy`, `trait Eq`, `fn eq`, `fn test`, plus 1 more. Inline `//~` annotations expect 1 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Nightly feature gates appear in crate attributes: `unboxed_closures`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unboxed-closures/unboxed-closure-sugar-equiv.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for closure trait lowering, call sugar, and closure kind inference.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=1. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unboxed-closures/unboxed-closure-sugar-equiv.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
