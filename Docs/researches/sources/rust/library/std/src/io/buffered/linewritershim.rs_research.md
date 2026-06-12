# Research: sources/rust/library/std/src/io/buffered/linewritershim.rs

## Purpose

`linewritershim.rs` contains the private implementation of line-buffered writing over an existing `BufWriter`. It avoids duplicating `BufWriter` internals while enabling newline-triggered flushing.

## Important APIs/Data Structures

- `LineWriterShim<'a, W> { buffer: &'a mut BufWriter<W> }`.
- `new()` wraps a mutable `BufWriter`.
- Internal helpers expose `inner`, `inner_mut`, `buffered`, and `flush_if_completed_line`.
- `Write` implementation provides custom `write`, `write_vectored`, `write_all`, and `flush`.
- It uses `core::slice::memchr::{memchr, memrchr}` to find newline bytes.

## Control Flow

For `write`, the shim finds the last newline in the incoming buffer. If none exists, it flushes a previously completed line if the existing buffer ends in `\n`, then delegates to normal `BufWriter::write`. If a newline exists, it flushes existing buffered data, writes bytes through the last newline directly to the inner writer once, and buffers an appropriate tail while respecting partial-write reporting.

For `write_vectored`, the shim finds the last input slice containing a newline. Without newline, it behaves like buffered vectored writing after flushing completed buffered lines. With newline, it flushes existing data, attempts one vectored write through that slice, stops on partial success, and buffers later tail slices if the full line region was written. If the inner writer has no vectored specialization, it falls back to the first non-empty slice through `write` for better partial-line handling.

`write_all` can combine existing buffered bytes and incoming complete lines before flushing, because it does not need to report partial byte counts.

## Dependencies

The file depends on `BufWriter` crate-visible methods (`buffer`, `write_to_buf`, `flush_buf`, `write`, `write_all`, `write_vectored`), `Write`, `IoSlice`, `io::Result`, and `memchr` scanning.

## Integration Points

`LineWriter` delegates every write method to this shim. Stdout buffering can also use the shim to apply line buffering over an existing `BufWriter`. Its behavior relies on `BufWriter` preserving buffer contents and returning `WriteZero` from flush failures after accepted bytes.

## Risks

Partial-write accounting is subtle: `write` must make at most one attempt to write new unbuffered data, return the number of accepted bytes, and avoid buffering partial lines in ways that cause premature later flushes. Vectored scanning can be slow for very many buffers, and comments note possible quadratic behavior in `write_all_vectored`. A zero-byte write after pre-flush has different reporting requirements depending on whether bytes were already accepted.

## Test/Build Signals

`io/buffered/tests.rs` includes regression coverage for erroneous flush retry, vectored line writes, ignored vectored specialization, partial line buffering, long tails, full buffer flushing, zero-write behavior, `write_all` errors, multiline partial buffering, and single formatted writes. These are the primary signals for this file.
