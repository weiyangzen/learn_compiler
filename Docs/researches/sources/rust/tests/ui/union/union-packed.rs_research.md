# Research: sources/rust/tests/ui/union/union-packed.rs

## Purpose

`sources/rust/tests/ui/union/union-packed.rs` is a rustc UI test focused on union type layout, field access, derive behavior, and unsafe semantics. It provides positive run-pass coverage for the source pattern named by `union-packed.rs`.

## Important APIs/Data Structures

Important declared items are `struct S`, `struct Sp1`, `struct Sp2`, `union U`, `union Up1`, `union Up2`, `union Up4c`, `const CS`, `const CSP1`, `const CSP2`, plus 13 more. Imports and external crate hooks are `std::mem::{size_of, size_of_val, align_of, align_of_val}`, `std::mem::{size_of, align_of}`. The source also exercises `union declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct S`, `struct Sp1`, `struct Sp2`, `union U`, `union Up1`, `union Up2`, plus 17 more. Runtime validation uses 54 assertion expression(s). The expected end state is successful compilation and execution.

## Dependencies

Source-level dependencies include `std::mem::{size_of, size_of_val, align_of, align_of_val}`, `std::mem::{size_of, align_of}`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/union/union-packed.rs`. Compiletest reads the directives (`run-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for union type layout, field access, derive behavior, and unsafe semantics.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: `run-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/union/union-packed.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
