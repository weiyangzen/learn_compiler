# Research: sources/rust/tests/ui/union/union-nonzero.rs

## Purpose

`sources/rust/tests/ui/union/union-nonzero.rs` is a rustc UI test focused on union type layout, field access, derive behavior, and unsafe semantics. It provides positive run-pass coverage for the source pattern named by `union-nonzero.rs`. The file-level comments state the scenario as: Tests that unions aren't subject to unsafe non-zero/niche-filling optimizations. For example, if a union `U` can contain both a `&T` and a `*const T`, there's definitely no bit-value that an `Option<U>` could reuse as `None`; this test makes sure that isn't done. Secondly, this tests the status quo (not a guarantee; subject to change!) to not apply such optimizations to types containing unions even if they're theoretically possible. (discussion: https://github.com/rust-lang/rust/issues/36394) Notably this nails down part of the behavior that `MaybeUninit` assumes: that an `Option<MaybeUninit<&u8>>` does not take advantage of non-zero optimization, and thus is a safe construct.

## Important APIs/Data Structures

Important declared items are `union U1`, `union U2`, `enum E`, `fn main`. Imports and external crate hooks are `std::mem::{size_of, transmute}`. The source also exercises `union declarations`, `unsafe operations`, ``MaybeUninit``.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `union U1`, `union U2`, `enum E`, `fn main`. Runtime validation uses 5 assertion expression(s). 1 explicit unsafe block(s) mark operations whose checking is part of the scenario. The expected end state is successful compilation and execution.

## Dependencies

Source-level dependencies include `std::mem::{size_of, transmute}`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/union/union-nonzero.rs`. Compiletest reads the directives (`run-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for union type layout, field access, derive behavior, and unsafe semantics.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: `run-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/union/union-nonzero.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
