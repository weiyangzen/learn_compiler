# Research: sources/rust-clippy/clippy_lints/src/methods/zst_offset.rs

## Purpose
Detects pointer offset calculations on zero-sized types.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, receiving the call expression and pointer receiver.

## Control Flow
The check inspects the pointee type of the receiver. If it is zero-sized, it emits a lint because offsetting a pointer by element count does not move the address meaningfully.

## Dependencies
Uses type inspection for raw pointers and pointee layout, HIR expressions, and `span_lint`.

## Integration Points
Emits `ZST_OFFSET` for pointer offset method calls selected by the parent methods lint.

## Risks
Pointer arithmetic on ZSTs can be intentional in unsafe abstractions, but it is often suspicious. The lint does not attempt a rewrite.

## Test/Build Signals
Tests should include raw pointers to ZSTs, non-ZST pointees, different offset methods, generic pointee types, and unsafe-code contexts.
