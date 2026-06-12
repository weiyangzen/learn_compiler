# Research: sources/rust/library/core/src/str/count.rs

## Purpose
Efficiently counts Unicode scalar values in a UTF-8 `str` by counting bytes that are not UTF-8 continuation bytes.

## Important APIs/data structures
`count_chars(s: &str) -> usize` is the public-in-module entry. Helpers are `do_count_chars`, `contains_non_continuation_byte`, `sum_bytes_in_usize`, and `char_count_general_case`. Constants are `USIZE_SIZE` and `UNROLL_INNER = 4`.

## Control flow
Small strings and `optimize_for_size` use the straightforward byte filter. Larger strings align bytes to `usize`, count head and tail normally, then processes the aligned body in 192-word chunks. Each word is transformed into per-byte 0/1 markers for non-continuation bytes, accumulated without byte overflow, then horizontally summed.

## Dependencies
Uses `core::intrinsics::unlikely` and `super::validations::utf8_is_cont_byte`. It relies on `slice::align_to::<usize>()` and `usize::repeat_u8/repeat_u16` bit masks.

## Integration points
`Chars::count` in `iter.rs` calls this for fast `str.chars().count()`.

## Risks
Correctness depends on valid UTF-8 input and on chunk sizes preventing per-byte overflow in the accumulated counts. Alignment fallback is intentionally conservative for unusual alignments or Miri symbolic alignment.

## Test/build signals
No local tests. Build signals include `feature = "optimize_for_size"`, const asserts for `CHUNK_SIZE`, and fallback behavior when alignment is unsuitable. Tests should cover ASCII, multi-byte Unicode, long strings, and alignment offsets.
