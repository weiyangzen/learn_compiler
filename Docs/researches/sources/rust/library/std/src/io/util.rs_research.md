# Research: sources/rust/library/std/src/io/util.rs

## Purpose
This file implements the concrete behavior of the standard I/O utility types `Empty`, `Repeat`, and `Sink`. These types back `std::io::empty`, `std::io::repeat`, and `std::io::sink`, providing zero-length input, infinite repeated-byte input, and discard-all output.

## Important APIs and Data Structures
- `impl Read for Empty`: always returns EOF, including vectored and borrowed-buffer reads.
- `impl BufRead for Empty`: exposes an empty buffer and reports no data left.
- `impl Seek for Empty`: all seek and position queries return `0`.
- `impl SizeHint for Empty`: upper bound is exactly `Some(0)`.
- `impl Write for Empty` and `impl Write for &Empty`: accepts all bytes and discards them.
- `impl Read for Repeat`: fills all requested buffers with `Repeat.byte`, supports vectored and borrowed-buffer reads, and rejects unbounded `read_to_end`/`read_to_string` with `OutOfMemory`.
- `impl SizeHint for Repeat`: lower bound is `usize::MAX` and upper bound is unbounded.
- `impl Write for Sink` and `impl Write for &Sink`: accepts and discards all output.

## Control Flow
The implementations are direct and branch-light. `Empty` returns successful zero-byte reads except exact-read variants, which return `READ_EXACT_EOF` when the caller requested a non-empty buffer. `Repeat` fills every byte in the target buffer and advances borrowed cursors to capacity; for vectored reads it loops across each slice and reuses `read`. `Sink` and writable `Empty` sum vectored buffer lengths or return the input length for scalar writes, while `write_all`, `write_fmt`, and `flush` are successful no-ops.

## Dependencies
The file depends on `crate::io` traits and buffer types: `Read`, `BufRead`, `Seek`, `Write`, `BorrowedCursor`, `IoSlice`, `IoSliceMut`, `SizeHint`, and the marker structs `Empty`, `Repeat`, and `Sink`. It uses `crate::fmt` for `write_fmt` signatures. Its sibling tests are compiled through `#[cfg(test)] mod tests`.

## Integration Points
These implementations are the behavior behind public `std::io` constructors. They are used by adapters such as `Take`, `Chain`, and iterator-style byte readers. The `is_read_vectored` and `is_write_vectored` choices affect adapter dispatch, especially avoiding forced vectored reads for chains involving `Empty` while allowing optimized writes to discard sinks.

## Risks
- `Repeat::read_buf` uses unsafe cursor mutation; the fill and advance operations must stay synchronized with initialized bytes.
- `Repeat::read_to_end` and `read_to_string` intentionally return `OutOfMemory` to avoid infinite allocation; changing that would create unbounded loops or allocations.
- Vectored write length summation can overflow in theory if a caller constructs total lengths above `usize::MAX`, though slice lengths are already `usize`.
- `Empty` as `Write` is counterintuitive but stable since 1.73; regressions would affect code using it as a no-op writer.

## Test/Build Signals
`sources/rust/library/std/src/io/util/tests.rs` validates reads, seeks, borrowed-buffer initialization, const constructors, sink behavior, and `Repeat` with `Take`. The file is part of `std::io` and is covered by normal library test builds.
