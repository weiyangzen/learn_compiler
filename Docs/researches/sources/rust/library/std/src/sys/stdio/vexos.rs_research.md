# Research: sources/rust/library/std/src/sys/stdio/vexos.rs

## Purpose
Implements VEXos serial-channel stdio.

## Important APIs and Data Structures
Defines `Stdin`, `Stdout`, `Stderr = Stdout`, `STDIO_CHANNEL = 1`, `STDIN_BUF_SIZE = 4096`, `STDOUT_BUF_SIZE = 2048`, `is_ebadf`, and `panic_output`.

## Control Flow
`Stdin::read` repeatedly calls `vexSerialReadChar` until the buffer is full or no byte is available. `Stdout::write` writes in 2048-byte chunks, flushing when the serial ring buffer lacks space, and stops on partial chunk writes. `flush` runs VEX tasks until the write buffer is fully free.

## Dependencies
Depends on `vex_sdk` serial APIs.

## Integration Points
Selected by `stdio/mod.rs` for Vexos. Panic output uses stdout.

## Risks
Flush can block up to millisecond-scale intervals. Large writes have custom blocking behavior to avoid recursive panic from overflowing the serial buffer.

## Test and Build Signals
No local tests; VEXos runtime serial tests validate behavior.
