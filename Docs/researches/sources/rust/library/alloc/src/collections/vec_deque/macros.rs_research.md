# Research: sources/rust/library/alloc/src/collections/vec_deque/macros.rs

## Purpose

`vec_deque/macros.rs` defines a helper macro for implementing `PartialEq` between `VecDeque` and slice-like right-hand side types. It centralizes the split-slice comparison logic needed when deque contents wrap in the ring buffer.

## Important APIs and Data Structures

- `__impl_slice_eq1!` accepts generic parameters, a left-hand side type, a right-hand side type, and extra constraints.
- The generated impl is `PartialEq<$rhs> for $lhs` with `T: PartialEq<U>`, allocator parameter `A: Allocator`, and caller-supplied bounds.
- The generated `eq` method uses `self.len()`, `self.as_slices()`, and `other[..].split_at(sa.len())`.

## Control Flow

The generated equality check first compares lengths and returns `false` on mismatch. For equal lengths, it gets the deque's two logical slices `(sa, sb)`, splits the other slice at the first deque-slice length, and compares `sa == oa && sb == ob`.

This avoids flattening or allocating when the deque wraps. A non-wrapped deque naturally has an empty second slice, and the same logic still works.

## Dependencies

The macro depends on expansion context providing `Allocator`, `PartialEq`, `len`, `as_slices`, and slice indexing for the right-hand side. It is intended for use inside the `vec_deque` module where allocator and deque type parameters are already in scope.

## Integration Points

Parent `VecDeque` code can invoke this macro to implement equality between `VecDeque<T, A>` and slices, arrays, or references to slice-like values. It ties public comparison behavior to the deque's canonical two-slice representation.

## Risks

The macro assumes `other[..]` is valid and has the same logical element order as the comparison target. Incorrect macro arguments could produce overly broad impls or conflicting trait implementations.

The split point is `sa.len()`, so correctness depends on `as_slices` returning the deque's remaining contents in logical order and with total length equal to `self.len()`.

## Test and Build Signals

Relevant signals include successful compilation of all macro-generated `PartialEq` impls without overlap, equality tests between wrapped and non-wrapped `VecDeque` values and slice-like operands, length-mismatch fast paths, and comparisons where the first physical slice is empty, partial, or full.
