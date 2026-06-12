# Research: sources/rust/library/std/src/io/impls/tests.rs

## Purpose

`impls/tests.rs` contains microbenchmarks for in-memory `Read` and `Write` implementations from `impls.rs`. It measures repeated fixed-size reads from slices and vectors and repeated writes into slice/vector-backed buffers.

## Important APIs/Data Structures

- Imports `crate::io::prelude::*` to bring `Read` and `Write` methods into scope.
- Uses `test::Bencher` and `test::black_box` for benchmark loops.
- Benchmarks operate on fixed byte arrays, borrowed slices, and `Vec<u8>` values.

## Control Flow

`bench_read_slice` creates a 1024-byte array and repeatedly reads eight 128-byte chunks through `&buf[..]`. Each iteration resets the reader slice so the same workload repeats.

`bench_write_slice` creates a 1024-byte mutable array and repeatedly writes eight 128-byte chunks through `&mut buf[..]`. `black_box` keeps the resulting writer state observable to the optimizer.

`bench_read_vec` mirrors the slice-read benchmark but starts from a `Vec<u8>`, relying on its slice view. `bench_write_vec` creates a vector with capacity and writes through its mutable slice view.

## Dependencies

The file depends on the in-memory implementations in `impls.rs` and the I/O prelude from `prelude.rs`. It also depends on the unstable benchmark harness available to the standard-library test environment.

## Integration Points

These benchmarks are performance signals for the small-copy special cases and slice-cursor advancement logic in `impls.rs`. They are not public API tests, but they guide changes to highly used in-memory I/O paths.

## Risks

The benchmarks are narrow. They do not validate EOF behavior, vectored I/O, UTF-8 conversion, `VecDeque`, `BorrowedCursor`, or `Arc` forwarding. They should not be treated as functional coverage.

The `bench_write_vec` workload writes through `&mut buf[..]` after creating a vector with capacity but zero length, so the effective writable slice is empty. That makes it a signal for current benchmark intent and should be reviewed carefully before using it as evidence for growing `Vec<u8>` writes.

## Test/Build Signals

These functions are `#[bench]` benchmarks, so they are run by the standard-library benchmark harness rather than ordinary unit-test execution. Successful compilation confirms the prelude imports and in-memory trait impls are available.
