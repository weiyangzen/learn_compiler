# Research: sources/rust/library/core/src/slice/memchr.rs

## Purpose
`memchr.rs` provides the core library's pure-Rust byte search primitives for finding the first or last occurrence of a byte in a `&[u8]`. It is adapted from `rust-memchr` and is exposed from `core` for reuse by higher-level library code while recommending the external `memchr` crate for general use.

## Important APIs/Data Structures
- `pub const fn memchr(x: u8, text: &[u8]) -> Option<usize>` returns the first matching byte index and is usable in const contexts.
- `pub fn memrchr(x: u8, text: &[u8]) -> Option<usize>` returns the last matching byte index.
- `contains_zero_byte(x: usize) -> bool` implements the word-at-a-time byte match primitive by detecting zero bytes after XORing with repeated target bytes.
- `LO_USIZE`, `HI_USIZE`, and `USIZE_BYTES` parameterize the word scanning algorithm for the target pointer width.
- `memchr_naive` is the byte-by-byte fallback for small slices and compile-time evaluation.

## Control Flow
`memchr` first handles slices shorter than two machine words with the naive loop. Longer runtime calls enter `memchr_aligned`, which uses `const_eval_select`: const evaluation falls back to the naive implementation, while runtime evaluation scans an initial unaligned prefix, then two aligned `usize` words at a time, and finally scans the remaining suffix byte-by-byte from the first potentially matching word.

`memrchr` works in reverse. It uses `align_to::<(usize, usize)>()` to determine prefix and suffix boundaries, scans the unaligned tail with `rposition`, walks the aligned body backward two words at a time until a possible match is detected, and then uses `rposition` on the remaining prefix/body range to return the exact last byte index.

## Dependencies
- Uses `crate::intrinsics::const_eval_select` to provide different const-time and runtime implementations with identical behavior.
- Depends on machine-word operations, `usize::repeat_u8`, `size_of::<usize>()`, pointer alignment, and raw pointer loads.
- Calls `super::from_raw_parts` to create the trailing search slice in the runtime `memchr` path.
- Uses slice APIs such as `align_to`, indexing, range slicing, `iter().rposition`, and raw `as_ptr`.

## Integration Points
- Re-exported as the hidden unstable `slice_internals` module from `slice::mod`.
- Serves internal consumers that need allocation-free byte search in `core`, such as string or slice routines that cannot depend on `std`.
- The implementation bridges const-compatible behavior and optimized runtime behavior, so changes affect both compile-time evaluation and normal execution.

## Risks
- The aligned word scans rely on pointer arithmetic and raw `usize` loads; loop bounds must guarantee that every load remains within the original slice.
- `ptr.align_offset(USIZE_BYTES)` and `align_to::<(usize, usize)>()` determine which bytes are handled by byte loops versus word loops. Mistakes around these boundaries could skip bytes or read out of bounds.
- Endianness is intentionally irrelevant because word detection only reports that some byte matched, but exact index selection still depends on the subsequent naive scan.
- The const path must remain behaviorally identical to the runtime path even though it is less optimized.

## Test/Build Signals
- No tests live in this file; expected coverage comes from core/std byte-search users and direct library tests for `memchr`/`memrchr` behavior.
- Important test cases include empty slices, small slices below `2 * size_of::<usize>()`, unaligned starts, unaligned tails, first/last byte matches, no matches, and repeated matches.
- Const-eval tests should exercise `memchr` specifically, because `memrchr` is not declared `const`.
- Miri or sanitizer-style runs are useful for validating the raw pointer load boundaries in the aligned scan loops.
