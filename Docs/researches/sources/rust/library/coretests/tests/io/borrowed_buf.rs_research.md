# Research: sources/rust/library/coretests/tests/io/borrowed_buf.rs

## Purpose
This file tests `core::io::BorrowedBuf` and its cursor behavior over initialized and uninitialized byte storage. It verifies filled length, initialized length, clearing, appending, reborrowing, and exposing unfilled buffers.

## Important APIs/Data Structures
The central API is `BorrowedBuf`, backed by `MaybeUninit<u8>` arrays or initialized byte slices. Cursor operations are used to advance filled bytes, mark initialized bytes, append data, reborrow a writer view, and inspect unfilled capacity.

## Control Flow
Each test constructs a buffer, performs one or more mutating operations, and asserts filled, initialized, and unfilled slices. Cursor tests check that writes through reborrowed cursors update the parent buffer as intended.

## Dependencies
The file depends on `core::io::BorrowedBuf`, `core::mem::MaybeUninit`, and unstable core I/O borrowed-buffer features from the crate root.

## Integration Points
It is included by `io/mod.rs` and protects buffer initialization contracts used by low-level I/O APIs that avoid unnecessary zeroing.

## Risks
The primary risks are unsound exposure of uninitialized memory, incorrect length accounting, cursor aliasing mistakes, and mismatches between filled and initialized regions.

## Test/Build Signals
Passing tests indicate the borrowed-buffer API maintains its initialization invariants through common write and cursor workflows.
