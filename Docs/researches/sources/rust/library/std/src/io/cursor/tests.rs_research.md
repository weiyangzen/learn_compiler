# Research: sources/rust/library/std/src/io/cursor/tests.rs

## Purpose

`cursor/tests.rs` validates `Cursor` implementations for in-memory reading, writing, seeking, vectored I/O, equality, const access, and write performance.

## Important APIs/Data Structures

- `Cursor`, `Read`, `Write`, `Seek`, `BufRead`, `IoSlice`, `IoSliceMut`, and `SeekFrom`.
- Helper functions `test_slice_writer` and `test_slice_writer_vectored` are reused across fixed-size cursor targets.
- Test targets include `Vec<u8>`, `&mut Vec<u8>`, `&mut [u8]`, boxed slices, arrays, immutable slices, and `Cursor<&[u8]>`.
- Benchmarks use `test::Bencher` and large `IoSlice` arrays.

## Control Flow

Writer tests first cover plain `Vec` behavior, then `Cursor<Vec<_>>` with positions past the current length to verify zero padding, preallocated vectors to verify overwrites, and borrowed vectors. Shared helper tests exercise fixed-size writes and vectored writes, ensuring short writes at capacity and no progress after capacity is reached.

Reader tests cover scalar and vectored reads from vectors, boxed slices, slices, and `Cursor<&[u8]>`, checking position/remaining length after each read. Seek tests cover writing after seeks, reading past end, seeking before zero, offsets beyond `i64::MAX`, and vector growth after seeking past end. Final tests check 32-bit overflow handling, `PartialEq`/`Eq`, const cursor APIs, and benchmarks for vector writes.

## Dependencies

The tests depend on the trait implementations in `io/cursor.rs`, core cursor APIs, allocator-backed `Vec`, fixed-size slice semantics, and target pointer width for the `usize::MAX` overflow test.

## Integration Points

These tests are the direct regression suite for `Cursor`'s `Read`, `Write`, `BufRead`, and `Seek` impls. They also support confidence in higher-level users such as `BufReader`, `BufWriter`, and `io::copy`, which commonly use cursors in their own tests.

## Risks

The sensitive cases are short writes for fixed-size storage, zero padding for vector writes after seeks past the end, signed seek overflow, failed reads moving the cursor to EOF, and platform-width-dependent vector allocation limits. Vectored reads and writes must stop at the same logical point as repeated scalar operations.

## Test/Build Signals

Signals include exact buffer contents after each write/seek sequence, exact cursor positions after reads and seeks, expected errors for negative seeks and oversized vector positions, successful const cursor compilation, and benchmarks compiling for scalar and vectored vector writes.
