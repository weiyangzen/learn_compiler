# Research: sources/rust/tests/ui/union/field_checks.rs

## Purpose

`sources/rust/tests/ui/union/field_checks.rs` is a rustc UI test focused on union type layout, field access, derive behavior, and unsafe semantics. It provides negative diagnostic coverage for the source pattern named by `field_checks.rs`.

## Important APIs/Data Structures

Important declared items are `union U1`, `union U2`, `union U22`, `union U23`, `union U24`, `union U3`, `union U32`, `union U4`, `union U5`, `impl Drop for U5`, plus 7 more. Imports and external crate hooks are `std::mem::ManuallyDrop`. The source also exercises `union declarations`, ``ManuallyDrop``.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `union U1`, `union U2`, `union U22`, `union U23`, `union U24`, `union U3`, plus 11 more. Inline `//~` annotations expect 5 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Source-level dependencies include `std::mem::ManuallyDrop`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/union/field_checks.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for union type layout, field access, derive behavior, and unsafe semantics.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=5. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/union/field_checks.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
