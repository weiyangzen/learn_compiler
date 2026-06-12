# Research: sources/rust/library/std/src/io/copy/tests.rs

## Purpose

`copy/tests.rs` validates `std::io::copy` correctness and confirms that its userspace fallback uses expected buffer specializations.

## Important APIs/Data Structures

- `ShortReader` simulates short reads and records the largest destination buffer it receives.
- `WriteObserver` records the largest slice passed to `write`.
- Tests use `repeat`, `take`, `sink`, `BufReader`, `BufWriter`, `Cursor`, `Vec`, `VecDeque`, and `io::copy`.
- Unix benchmark module uses `File`, `/dev/zero`, `/dev/null`, and `BufReader`.

## Control Flow

`copy_copies` checks normal EOF-driven copying for small and larger dynamic-reader/dynamic-writer cases. The specialization tests build artificial readers and writers with capacities chosen to reveal which implementation path ran: `BufWriter` should expose its large spare buffer to the reader, `BufReader` should expose its internal buffer to the writer, `Vec` should use a large `read_to_end` path, and slice/`VecDeque` sources should be written in one logical pass.

The Unix benchmark repeatedly copies a fixed byte count from `/dev/zero` through a large `BufReader` into `/dev/null`, resetting the `take` limit each iteration.

## Dependencies

The tests depend on `io::copy`, buffering adapters, `VecDeque::as_slices`, `Write::write_all_vectored`, `DEFAULT_BUF_SIZE`, and Unix device files for the benchmark.

## Integration Points

This file directly validates specialization behavior in `io/copy.rs` and indirectly validates `BufReader::capacity`, `BufReader::buffer`, `BufWriter::buffer_mut`, and `BufWriter::flush_buf` integration. It also checks that dynamic dispatch still follows the generic copy contract.

## Risks

The tests infer specialization through observed buffer sizes, so implementation changes that remain correct but use different thresholds may need test updates. Benchmarks are Unix-only and skipped where `/dev` is absent. The tests focus on fallback userspace behavior; kernel offload paths are not the main target here.

## Test/Build Signals

Signals are exact copied byte counts, sink lengths matching source sizes, observed buffer sizes larger than `DEFAULT_BUF_SIZE` where specialization is expected, and `VecDeque`/slice sources being fully consumed or observed as large writes. The Unix benchmark should compile on supported Unix targets.
