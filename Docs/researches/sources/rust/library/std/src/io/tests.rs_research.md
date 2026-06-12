# Research: sources/rust/library/std/src/io/tests.rs

## Purpose
This file is the main unit-test and benchmark coverage for `std::io` extension behavior. It validates `Read`, `BufRead`, `Seek`, `Take`, `Chain`, `BorrowedBuf`, `IoSlice`, `IoSliceMut`, vectored writes, default `read_to_end`, and error translation behavior using in-memory readers and writers.

## Important APIs and Data Structures
- Imports `Cursor`, `BorrowedBuf`, `SeekFrom`, `repeat`, `BufRead`, `BufReader`, `DEFAULT_BUF_SIZE`, `IoSlice`, `IoSliceMut`, `Read`, `Seek`, and `Write`.
- Helper `cmp_bufread` compares two `BufRead` streams by repeatedly using `fill_buf` and `consume`.
- `ExampleHugeRangeOfZeroes` models a seekable reader near `u64::MAX` to exercise `Take` offset math.
- `ExampleSliceReader` uses the default `Read::read_to_end` path instead of slice-specialized code.
- `TestWriter` simulates partial vectored writes by limiting the number of buffers and bytes per call.
- `DataAndErrorReader` writes data through `read_buf` and then returns an error, checking partial-progress preservation.

## Control Flow
Tests are organized around individual trait methods and adapters. Early tests cover delimiter-based `BufRead` operations (`read_until`, `skip_until`, `split`, `read_line`, `lines`) and EOF behavior. Middle tests verify `read_to_end`, `read_to_string`, exact reads, `BorrowedCursor` overflow, `Take` EOF, `Chain` buffering, size hints, and seek-position preservation. Later tests cover `IoSlice` advancement, `write_all_vectored` retry behavior through a partial writer, panic paths for malformed `Read` implementations, and preservation of already-read bytes when a later error occurs.

## Dependencies
The file depends only on the local `std::io` implementation and core/alloc utilities exposed through `crate`. Benchmarks depend on the unstable `test::Bencher` made available by `std` test configuration. Several tests use `cfg!(miri)` or `#[cfg_attr(miri, ignore)]` to keep heavy workloads practical under Miri.

## Integration Points
These tests protect shared default-method contracts consumed by all `Read`, `BufRead`, `Seek`, and `Write` implementors in `std`. They also guard invariants used by higher-level I/O adapters: `Take` must not overrun limits, `Chain` must not treat zero-length reads as EOF, `BufReader` must reject broken readers, and `write_all_vectored` must advance slices correctly across partial writes.

## Risks
- Many cases are regression tests for subtle state transitions, especially partial reads followed by errors.
- `Take` seek math near `u64::MAX` is vulnerable to overflow or incorrect inner-position calculation.
- Unsafe-adjacent `BorrowedBuf` and `BorrowedCursor` invariants rely on correct lengths and initialization tracking.
- Vectored I/O behavior can regress if `IoSlice::advance_slices` or `write_all_vectored` changes its treatment of empty buffers and partial writes.

## Test/Build Signals
The file itself is test-only and is built under `#[cfg(test)]` from the `io` module. It contains many `#[test]` functions plus benchmarks for `read_to_end` and `Take` reading. Passing signals include expected EOF errors, preserved buffers on exact-read failures, expected panics for malformed implementations, and benchmark compilation outside Miri-heavy paths.
