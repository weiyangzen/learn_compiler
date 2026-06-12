# Research: sources/rust/library/std/src/io/buffered/bufwriter.rs

## Purpose

`bufwriter.rs` implements `BufWriter<W>`, a buffered adapter that batches small writes before sending them to an underlying `Write` target.

## Important APIs/Data Structures

- `BufWriter<W> { buf: Vec<u8>, panicked: bool, inner: W }`.
- Constructors: `new`, `with_capacity`, crate-private `try_new_buffer`, and `with_buffer`.
- Recovery/extraction APIs: `into_inner`, `into_parts`, `WriterPanicked`.
- Buffer APIs: `buffer`, crate-private `buffer_mut`, `capacity`, `write_to_buf`, and `flush_buf`.
- `Write` implementation covers `write`, `write_all`, vectored writes, `flush`, and `is_write_vectored`.
- `Seek` flushes pending data before delegating; `Drop` attempts a best-effort flush unless the inner writer panicked.

## Control Flow

Fast-path `write` and `write_all` append directly into spare capacity when the input is smaller than available space. Cold paths flush first when needed, then either bypass the buffer for inputs at least as large as capacity or append into the now-empty buffer. `flush_buf()` writes the buffered prefix in a loop until all bytes are written, ignoring interruptions and converting zero-length success into `WriteZero`.

`flush_buf()` uses a local `BufGuard` that tracks how many bytes were successfully written and drains that prefix from the buffer on drop, preserving spare capacity. The `panicked` flag is set around inner writer calls so `Drop` does not flush again after an unwinding write. `into_parts()` uses `ManuallyDrop` and `ptr::read` to recover the inner writer and either the buffer or `WriterPanicked`.

## Dependencies

The file depends on `Write`, `Seek`, `SeekFrom`, `IoSlice`, `DEFAULT_BUF_SIZE`, `IntoInnerError`, `ErrorKind`, `Vec`, `ManuallyDrop`, `ptr`, and formatting/error traits.

## Integration Points

`BufWriter` is exported by the buffered module and used directly by applications, `LineWriter`, stdout buffering, and `io::copy`'s writer-side specialization. `LineWriterShim` relies on crate-visible internals such as `write_to_buf`, `flush_buf`, and `buffer_mut` to implement line buffering efficiently.

## Risks

Partial writes and panics are the core risk. The buffer must retain unwritten bytes after errors, avoid duplicate writes after a panic, and never deinitialize spare capacity relied on by copy specialization. Direct large-write bypass must preserve `Write::write` semantics. `Drop` ignores errors, so users must call `flush` or `into_inner` for reliable error reporting.

## Test/Build Signals

Tests in `io/buffered/tests.rs` cover buffering thresholds, `into_inner`, seeking, drop during panic, panic-in-write behavior, aliasing regression for `into_parts`, and line-writer interactions. `io/copy/tests.rs` checks the `BufWriter` specialization provides large read buffers and coalesced writes.
