# Research: sources/rust/tests/ui/unsized/relaxed-bounds-invalid-places.rs

## Purpose

`sources/rust/tests/ui/unsized/relaxed-bounds-invalid-places.rs` is a rustc UI test focused on DST, Sized bounds, unsizing, and unsized type diagnostics. It provides negative diagnostic coverage for the source pattern named by `relaxed-bounds-invalid-places.rs`. The file-level comments state the scenario as: Test various places where relaxed bounds are not permitted. Relaxed bounds are only permitted inside impl-Trait, assoc ty item bounds and on type params defined by the closest item.

## Important APIs/Data Structures

Important declared items are `struct S1`, `struct S2`, `struct S3`, `trait Trait`, `struct S4`, `struct S5`, `fn f`, `struct S6`, `trait Tr`, `type O0`, plus 3 more. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `trait objects`, ``?Sized` bounds`, ``Sized` bounds`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct S1`, `struct S2`, `struct S3`, `trait Trait`, `struct S4`, `struct S5`, plus 7 more. Inline `//~` annotations expect 14 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsized/relaxed-bounds-invalid-places.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for DST, Sized bounds, unsizing, and unsized type diagnostics.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=14. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsized/relaxed-bounds-invalid-places.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
