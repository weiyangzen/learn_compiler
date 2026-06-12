# Research: sources/rust/tests/ui/typeck/qualified-path-params.rs

## Purpose

`sources/rust/tests/ui/typeck/qualified-path-params.rs` is a rustc UI test focused on type checking and diagnostic recovery. It provides negative diagnostic coverage for the source pattern named by `qualified-path-params.rs`. The file-level comments state the scenario as: Check that qualified paths with type parameters fail during type checking and not during parsing

## Important APIs/Data Structures

Important declared items are `struct S`, `trait Tr`, `type A`, `impl Tr for S`, `type A`, `impl S`, `fn f`, `type A`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct S`, `trait Tr`, `type A`, `impl Tr for S`, `type A`, `impl S`, plus 3 more. Inline `//~` annotations expect 3 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/typeck/qualified-path-params.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for type checking and diagnostic recovery.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=3. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/typeck/qualified-path-params.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
