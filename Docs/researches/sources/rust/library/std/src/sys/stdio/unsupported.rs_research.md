# Research: sources/rust/library/std/src/sys/stdio/unsupported.rs

## Purpose
Provides inert stdio for targets without real standard streams.

## Important APIs and Data Structures
Defines `Stdin`, `Stdout`, `Stderr = Stdout`, `STDIN_BUF_SIZE = 0`, `is_ebadf`, and `panic_output`.

## Control Flow
Reads return EOF-like success, with exact-read methods returning EOF errors for nonempty buffers. Writes accept all bytes and report success without output. `panic_output` returns `None`.

## Dependencies
Depends only on standard io traits and buffer cursor/slice types.

## Integration Points
Selected as fallback by `stdio/mod.rs` and imported by some output-only targets for stdin behavior.

## Risks
Silent write success can hide missing output on unsupported platforms. `is_ebadf` returns true for all errors.

## Test and Build Signals
No local tests; build coverage and higher-level behavior on unsupported targets are the main signals.
