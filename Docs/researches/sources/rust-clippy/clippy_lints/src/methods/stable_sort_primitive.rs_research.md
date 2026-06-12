# Research: sources/rust-clippy/clippy_lints/src/methods/stable_sort_primitive.rs

## Purpose
Flags stable sorting of primitive values where unstable sorting is sufficient and faster.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. It inspects the receiver element type and the sort method call.

## Control Flow
The check determines whether the receiver is a slice or vector of primitive values and whether the stable sort method can be replaced. It emits a suggestion to use the corresponding unstable sort method.

## Dependencies
Uses type inspection, diagnostics with suggestions, and HIR method-call data.

## Integration Points
Emits `STABLE_SORT_PRIMITIVE`. The parent method lint routes sort calls to this module.

## Risks
Stable and unstable sorting differ in relative ordering of equal elements. For primitive values this is usually irrelevant, but observable equal-element identity should remain a consideration for tests.

## Test/Build Signals
Tests should include primitive slices, non-primitive types, `sort` and `sort_by` variants as applicable, and contexts where stability could matter.
