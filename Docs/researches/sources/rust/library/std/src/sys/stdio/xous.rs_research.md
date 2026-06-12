# Research: sources/rust/library/std/src/sys/stdio/xous.rs

## Purpose
`xous.rs` provides Xous-specific standard I/O plumbing for Rust `std`. It keeps stdin on the unsupported implementation, routes stdout/stderr to the Xous log server, and exposes a panic writer that can send panic text to both logging and the optional graphical panic display.

## Important APIs/Data Structures
- `pub type Stdin = unsupported_stdio::Stdin` and `STDIN_BUF_SIZE` delegate input support to `unsupported.rs`.
- `Stdout` and `Stderr` are zero-sized writers with `new()` constructors.
- `impl io::Write for Stdout/Stderr` chunk output into page-aligned `LendBuffer([u8; 4096])` values.
- `PanicWriter { log, gfx }` stores Xous `Connection`s for panic output.
- `panic_output()` initializes panic logging with `LogScalar::BeginPanic` and optionally connects to `panic-to-screen!`.

## Control Flow
Normal writes fetch `log_server()`, copy caller bytes into a 4096-byte aligned lend buffer, and send each chunk with `lend(..., LogLend::StandardOutput/StandardError, ...)`. The functions report the original buffer length and do not make `flush()` observable. Panic output first notifies the log server that panic mode began, then `PanicWriter::write` emits scalar chunks to the log server and, if available, lends a page-aligned request buffer to the graphics panic handler.

## Dependencies
- `crate::os::xous::ffi::{Connection, lend, try_lend, try_scalar}` for message passing.
- `crate::os::xous::services::{LogLend, LogScalar, log_server, try_connect}` for service IDs.
- `crate::io::Write` and unsupported stdio for stdin fallback.

## Integration Points
- Used by the Xous `std::io` backend for process stdout/stderr.
- Panic formatting calls `panic_output()` to obtain a best-effort writer.
- The log server and graphics panic server define the external message protocol.

## Risks
- Normal output uses `lend(...).unwrap()`, so logging transport failure can panic during ordinary writes.
- Manual copying into fixed 4096-byte buffers must preserve `chunk.len()` so stale zero bytes are not transmitted.
- Panic graphics output is best effort; full connection tables or absent graphics server silently drop that path.
- `is_ebadf()` always returns true, which is broad and depends on higher layers tolerating the coarse Xous error model.

## Test/Build Signals
- Xous builds should compile this file with the Xous FFI/service enums in sync.
- Runtime stdout/stderr tests should verify chunking beyond 4096 bytes.
- Panic tests should check that absence of `panic-to-screen!` does not break log output.
