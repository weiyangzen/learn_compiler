# Research: sources/rust/library/std/src/io/buffered/tests.rs

## Purpose

`buffered/tests.rs` validates `BufReader`, `BufWriter`, and `LineWriter` behavior, including seek semantics, partial reads/writes, vectored writes, panic safety, initialization tracking, and performance benchmarks.

## Important APIs/Data Structures

- Test helpers: `ShortReader`, `ProgrammableSink`, `WriteRecorder`, and `RecordedEvent`.
- Public adapters under test: `BufReader`, `BufWriter`, and `LineWriter`.
- I/O APIs: `Read`, `Write`, `BufRead`, `Seek`, `read_buf`, `BorrowedBuf`, `IoSlice`, and `SeekFrom`.
- Panic/concurrency helpers: `panic::catch_unwind`, `thread`, and `AtomicUsize`.

## Control Flow

The first section checks `BufReader` read/refill behavior, `read_buf`, seek and stream-position rules, buffer invalidation, underflow paths, and consumption by `read_to_end`/`read_to_string`. The next section checks `BufWriter` buffering thresholds, flushing, `into_inner`, and seek-before-write behavior. Basic `read_until`, `read_line`, and `lines` coverage verifies `BufRead` helpers over a buffered reader.

The line-writer section uses configurable writers to force partial writes, write errors, flush errors, zero-byte writes, vectored writes, long tails, and multiline buffering. Final tests check formatted writes, full-buffer initialization tracking for `BufReader`, and a `BufWriter::into_parts` aliasing regression.

## Dependencies

The tests depend on `crate::io` implementations, `MaybeUninit`/`BorrowedBuf` initialization semantics, panic unwinding for specific panic tests, and thread support except on targets where those tests are ignored. Benchmarks depend on the unstable test harness.

## Integration Points

These tests are the main regression suite for the buffered adapters implemented in `bufreader.rs`, `buffer.rs`, `bufwriter.rs`, `linewriter.rs`, and `linewritershim.rs`. They also exercise default trait methods such as `read_until`, `read_line`, `lines`, `write_all`, `write_fmt`, and `write_all_vectored`.

## Risks

The suite intentionally encodes subtle contracts: no duplicate flush after panics, correct byte counts after partial line writes, `WriteZero` propagation after accepted bytes, and stream-position panic behavior when the inner reader is externally desynchronized. Because many checks use small artificial capacities, changes that only fail with large buffers or OS writers may need additional integration coverage. Benchmarks are not correctness tests.

## Test/Build Signals

A clean run of these tests indicates buffered adapters preserve data, positions, and error behavior. Important signals include successful panic-safety tests under unwind, line-writer regression tests for issue-style edge cases, Miri-friendly initialization tests, and benchmarks compiling for `BufReader`/`BufWriter` construction and small-read workloads.
