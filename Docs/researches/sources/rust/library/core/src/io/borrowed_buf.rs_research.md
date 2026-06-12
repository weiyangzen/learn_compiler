# Research: sources/rust/library/core/src/io/borrowed_buf.rs

## Purpose
This file implements `BorrowedBuf` and `BorrowedCursor`, unstable core I/O buffer primitives for safely filling possibly uninitialized byte buffers. It tracks which bytes are filled and whether the remaining capacity is initialized, allowing readers to avoid unnecessary zeroing while preserving initialization invariants.

## Important APIs/data structures
`BorrowedBuf<'data>` wraps `&'data mut [MaybeUninit<u8>]` with `filled: usize` and `init: bool`. It can be constructed from initialized `&mut [u8]`, uninitialized `&mut [MaybeUninit<u8>]`, or an unfilled `BorrowedCursor`. It exposes capacity/length queries, filled slices, consuming filled-slice accessors, `unfilled`, `clear`, and unsafe `set_init`. `BorrowedCursor<'a>` offers `reborrow`, `capacity`, `written`, `as_mut`, `advance_checked`, unsafe `advance`, `ensure_init`, `append`, and `with_unfilled_buf`.

## Control flow
The main flow is: create a `BorrowedBuf`, request an unfilled `BorrowedCursor`, write into the cursor, then advance or append to increase `filled`. `ensure_init` zeroes the whole unfilled region only when `init` is false, then marks the buffer initialized. `with_unfilled_buf` creates a nested `BorrowedBuf` for the cursor's remaining region, runs a closure, checks the underlying buffer pointer was not replaced, and folds the nested filled/init state back into the original cursor.

## Dependencies
The implementation uses `crate::mem::{self, MaybeUninit}`, `crate::ptr`, `crate::fmt`, slice `assume_init_ref`/`assume_init_mut`, `MaybeUninit` slice writes, and carefully justified `mem::transmute` to shorten lifetimes for cursor reborrowing. It is re-exported by `core::io::mod` under `core_io_borrowed_buf`.

## Integration points
These types are intended for `Read`-like implementations in `std` and `core` I/O internals that can fill uninitialized buffers. `BorrowedCursor::with_unfilled_buf` is an integration bridge for APIs that expect a `BorrowedBuf` rather than raw cursor access.

## Risks
The core risk is unsound initialization tracking. Unsafe callers must only call `set_init` or `advance` after bytes are truly initialized, and `as_mut` callers must not uninitialize bytes that are marked initialized. The lifetime covariance transmute is valid only because the cursor never assigns a replacement into its `buf` field. `advance` does not bounds-check, so misuse can make `filled` exceed capacity.

## Test/build signals
Tests should cover construction from initialized and uninitialized slices, filled-slice access, clear behavior, append capacity panics, checked advance panics, `ensure_init` zeroing, reborrow behavior, and `with_unfilled_buf` pointer-replacement detection. Miri is a strong signal for initialization and aliasing invariants.
