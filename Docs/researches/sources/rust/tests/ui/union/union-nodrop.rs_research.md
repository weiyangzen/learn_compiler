# Research: sources/rust/tests/ui/union/union-nodrop.rs

## Purpose

`sources/rust/tests/ui/union/union-nodrop.rs` is a rustc UI test focused on union type layout, field access, derive behavior, and unsafe semantics. It provides positive run-pass coverage for the source pattern named by `union-nodrop.rs`. The file-level comments state the scenario as: Constant expressios allow `NoDrop` to go out of scope, unlike a value of the interior type implementing `Drop`.

## Important APIs/Data Structures

Important declared items are `struct NeedDrop`, `impl Drop for NeedDrop`, `fn drop`, `static X`, `const Y`, `fn _f`, `union NoDrop`, `struct Foo`, `struct Baz`, `union ActuallyDrop`, plus 2 more. Imports and external crate hooks are `std::mem::needs_drop`, `std::mem::ManuallyDrop`. The source also exercises `union declarations`, ``ManuallyDrop``.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct NeedDrop`, `impl Drop for NeedDrop`, `fn drop`, `static X`, `const Y`, `fn _f`, plus 6 more. Runtime validation uses 6 assertion expression(s). The expected end state is successful compilation and execution.

## Dependencies

Source-level dependencies include `std::mem::needs_drop`, `std::mem::ManuallyDrop`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/union/union-nodrop.rs`. Compiletest reads the directives (`run-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for union type layout, field access, derive behavior, and unsafe semantics.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: `run-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/union/union-nodrop.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
