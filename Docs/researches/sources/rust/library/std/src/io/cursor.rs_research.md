# Research: sources/rust/library/std/src/io/cursor.rs

## Purpose

`cursor.rs` implements `std::io` traits for `core::io::Cursor<T>`, allowing in-memory buffers to behave like seekable readers and writers.

## Important APIs/Data Structures

- Re-export: `pub use core::io::Cursor`.
- `Seek` for `Cursor<T>` where `T: AsRef<[u8]>`.
- `Read` and `BufRead` for `Cursor<T>` over any `AsRef<[u8]>`.
- Slice write helpers: `slice_write`, `slice_write_vectored`, `slice_write_all`, and `slice_write_all_vectored`.
- Vec write helpers: `reserve_and_pad`, unsafe `vec_write_all_unchecked`, `vec_write_all`, and `vec_write_all_vectored`.
- `Write` implementations for `Cursor<&mut [u8]>`, `Cursor<&mut Vec<u8, A>>`, `Cursor<Vec<u8, A>>`, `Cursor<Box<[u8], A>>`, and `Cursor<[u8; N]>`.

## Control Flow

Seeking sets absolute positions directly for `Start` and uses checked signed addition for `Current` and `End`, returning `InvalidInput` on negative or overflowing results. Reads split the cursor into consumed and remaining slices, delegate to slice reads, then advance the cursor by the number of bytes written into the caller's buffer. `read_exact` moves to EOF on failure.

Fixed-size writers clamp the cursor position to the slice length and write only available bytes, returning short writes or `WRITE_ALL_EOF` as required. Vec writers convert the cursor position to `usize`, reserve enough capacity, zero-pad gaps when seeking past the current length, copy bytes into place, extend length if needed, and advance the cursor. Vectored vec writes first compute a saturating total length to avoid unchecked overflow.

## Dependencies

The file depends on `core::io::Cursor` methods such as `split` and `into_parts_mut`, `Read`, `Write`, `BufRead`, `BorrowedCursor`, `IoSlice`, `IoSliceMut`, `SeekFrom`, `ErrorKind`, allocator-generic `Vec`, and `cmp`.

## Integration Points

Cursor trait impls support many tests and examples in `std::io`, including buffered adapters, copy tests, and in-memory file-like operations. The `Vec` implementations are important for `io::copy` into memory and for APIs expecting a `Write + Seek` target.

## Risks

Position arithmetic is the primary risk: cursor positions are `u64`, but vector lengths and allocations are `usize`. The code must reject positions that cannot fit in a `Vec`, avoid overflow while reserving, and correctly zero-fill gaps. Unsafe vector copying requires enough capacity and initialized bytes up to the new length. Fixed-size writes must report short writes accurately without advancing beyond logical capacity.

## Test/Build Signals

`io/cursor/tests.rs` covers read/write, vectored operations, fixed and resizing targets, seeks before zero and past end, large `i64` offsets, write-past-`usize::MAX` on 32-bit, equality traits, const cursor access, and write benchmarks. Successful buffered and copy tests also exercise cursor behavior indirectly.
