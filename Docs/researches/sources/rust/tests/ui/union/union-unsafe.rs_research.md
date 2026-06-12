# Research: sources/rust/tests/ui/union/union-unsafe.rs

## Purpose

`sources/rust/tests/ui/union/union-unsafe.rs` is a rustc UI test focused on union type layout, field access, derive behavior, and unsafe semantics. It provides negative diagnostic coverage for the source pattern named by `union-unsafe.rs`. The file-level comments state the scenario as: field that does not drop but is not `Copy`, either

## Important APIs/Data Structures

Important declared items are `union U1`, `union U2`, `union U3`, `union U4`, `union U5`, `union URef`, `union URefCell`, `fn deref_union_field`, `union A`, `union B`, plus 12 more. Imports and external crate hooks are `std::cell::RefCell`, `std::mem::ManuallyDrop`, `std::ops::Deref`, `std::ops::Deref`. The source also exercises ``Deref`/`DerefMut``, `union declarations`, `unsafe operations`, ``ManuallyDrop``.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `union U1`, `union U2`, `union U3`, `union U4`, `union U5`, `union URef`, plus 16 more. 2 explicit unsafe block(s) mark operations whose checking is part of the scenario. Inline `//~` annotations expect 14 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Source-level dependencies include `std::cell::RefCell`, `std::mem::ManuallyDrop`, `std::ops::Deref`, `std::ops::Deref`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/union/union-unsafe.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for union type layout, field access, derive behavior, and unsafe semantics.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=14. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/union/union-unsafe.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
