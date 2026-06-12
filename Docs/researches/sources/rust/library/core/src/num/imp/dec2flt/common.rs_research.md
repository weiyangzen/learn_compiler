# Research: sources/rust/library/core/src/num/imp/dec2flt/common.rs

## Purpose

This file contains small shared utilities for the internal decimal-to-float parser. It provides byte-slice helpers optimized for parsing decimal digits and a compact `BiasedFp` representation used by conversion algorithms before final primitive float construction.

## Important APIs/Data Structures

- `pub(crate) trait ByteSlice` extends `[u8]` with:
  - `read_u64` for little-endian reading of the first eight bytes.
  - `write_u64` for little-endian writing of the first eight bytes.
  - `offset_from` for computing consumed length relative to another slice.
  - `parse_digits` for iterating leading ASCII decimal digits and returning the unconsumed suffix.
- `impl ByteSlice for [u8]` provides inline implementations intended to reduce bounds checks in hot parser loops.
- `pub(crate) fn is_8digits(v: u64) -> bool` checks whether all eight bytes in a loaded word are ASCII digits using branchless arithmetic.
- `pub struct BiasedFp { pub m: u64, pub p_biased: i32 }` represents an intermediate `m * 2^p` form where the exponent is already biased for later bit assembly.
- `BiasedFp::zero_pow2(p_biased)` constructs a zero significand at a supplied biased exponent.

## Control Flow

`read_u64` copies `self[..8]` into a temporary array and calls `u64::from_le_bytes`; `write_u64` stores the little-endian bytes back into the first eight elements. `parse_digits` loops with `split_first`, converts each byte by `wrapping_sub(b'0')`, invokes the callback when the result is less than 10, and stops at the first non-digit while returning the remaining slice. `is_8digits` checks all byte lanes simultaneously by adding and subtracting constants and testing high bits, avoiding per-byte branches. `BiasedFp::zero_pow2` is a simple const constructor.

## Dependencies

- Uses only `core` primitives and slice APIs.
- Assumes callers pass slices with at least eight bytes to `read_u64` and `write_u64`.
- Is consumed by sibling `dec2flt` parser/conversion modules that need fast digit scanning and intermediate biased floating-point values.

## Integration Points

`ByteSlice` is a parser-internal ergonomics and performance layer. `parse_digits` likely handles scalar digit runs, while `read_u64` plus `is_8digits` supports fast paths that process eight bytes at a time. `offset_from` helps compute how many bytes were consumed without raw pointer arithmetic. `BiasedFp` is the handoff type for algorithms that produce a rounded significand and biased exponent before constructing `f32`, `f64`, or `f16` bits.

## Risks

- `read_u64` and `write_u64` will panic on slices shorter than eight bytes; callers must guard lengths before using the fast path.
- `offset_from` is length-based, not pointer-based. It is correct only when both slices are suffixes of the same original buffer in the expected order.
- `is_8digits` assumes ASCII bytes loaded into a `u64`; using it on non-ASCII encodings or unrelated bytes would only answer the ASCII digit predicate.
- `BiasedFp` stores a biased exponent, so code using it must not accidentally treat `p_biased` as an unbiased exponent.

## Test/Build Signals

Tests should cover `parse_digits` with empty input, all-digit input, mixed digit/non-digit input, and callback ordering. Fast-path tests should verify `is_8digits` for all digit bytes, boundary bytes around `'0'` and `'9'`, and mixed invalid bytes in each lane. Integration tests should include `dec2flt` parsing of long digit sequences, inputs ending before eight bytes, and conversion cases that produce zero with a nontrivial biased exponent.
