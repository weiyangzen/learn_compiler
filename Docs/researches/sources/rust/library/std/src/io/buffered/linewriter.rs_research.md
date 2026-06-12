# Research: sources/rust/library/std/src/io/buffered/linewriter.rs

## Purpose

`linewriter.rs` implements `LineWriter<W>`, a `Write` adapter that buffers incomplete lines and flushes completed lines when newline bytes are observed.

## Important APIs/Data Structures

- `LineWriter<W> { inner: BufWriter<W> }` reuses `BufWriter` storage and flushing.
- Constructors: `new` with a 1024-byte default and `with_capacity`.
- Accessors: `get_ref`, `get_mut`, and `into_inner`.
- `Write` implementation delegates all write forms through `LineWriterShim`.
- `Debug` reports the wrapped writer and buffer occupancy.

## Control Flow

Construction wraps the inner writer in a `BufWriter`. Each call to `write`, `write_all`, `write_vectored`, `write_all_vectored`, or `write_fmt` creates a temporary `LineWriterShim` over the inner `BufWriter` and delegates line-aware logic to it. `flush` simply flushes the underlying `BufWriter`, including any partial line. `into_inner` flushes through `BufWriter::into_inner` and rewrites `IntoInnerError<BufWriter<W>>` into `IntoInnerError<LineWriter<W>>`.

## Dependencies

The file depends on `BufWriter`, `LineWriterShim`, `IntoInnerError`, `IoSlice`, `Write`, and formatting traits.

## Integration Points

`LineWriter` is exported by `io::buffered::mod.rs` and serves user-facing line buffering. It is also a pattern for stdout-like line-buffered behavior because `LineWriterShim` can temporarily apply line semantics to an existing `BufWriter`.

## Risks

Most semantic risk is delegated to `LineWriterShim`, but this wrapper must preserve public error recovery through `into_inner` and must ensure every write entry point uses line-aware behavior. A missed delegation path would make some writes block-buffered instead of line-buffered. The 1024-byte default is an implementation choice and should not become a user-visible guarantee beyond current docs.

## Test/Build Signals

`io/buffered/tests.rs` covers line flushing, vectored writes, partial writes, `write_all`, formatted writes, and error behavior. Rustdoc examples should compile, and tests should show partial lines remain buffered until flush/drop while newline-terminated lines reach the inner writer promptly.
