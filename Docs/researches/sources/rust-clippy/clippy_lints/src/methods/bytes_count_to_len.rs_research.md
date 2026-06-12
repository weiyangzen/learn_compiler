# Research: sources/rust-clippy/clippy_lints/src/methods/bytes_count_to_len.rs

## Purpose
Detects `.bytes().count()` on `str` or `String` values and suggests `.len()`, which is clearer and cheaper.

## Important APIs/Data Structures
The single entry point is `check`, receiving the whole expression, the `.count()` receiver, and the original `.bytes()` receiver. It uses rustc type-dependent method IDs and receiver type checks.

## Control Flow
The check verifies that `.count()` is being called on the `str::bytes` iterator and that the original receiver is `str` or `String`. It then emits a replacement using the original receiver snippet plus `.len()`.

## Dependencies
Uses `clippy_utils` diagnostics, snippets, and `MaybeDef`. Rustc type APIs resolve the associated method implementation and receiver type.

## Integration Points
Called by the methods lint dispatcher when it sees `.bytes().count()`-style chains under `BYTES_COUNT_TO_LEN`.

## Risks
Risk is low because `str::bytes().count()` equals byte length. Snippet extraction can still lower applicability when source is unusual.

## Test/Build Signals
Tests should include `str`, `String`, references, non-string byte iterators, macro spans, and chained receivers.
