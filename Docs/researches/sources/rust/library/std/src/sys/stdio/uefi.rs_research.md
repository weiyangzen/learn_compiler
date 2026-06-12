# Research: sources/rust/library/std/src/sys/stdio/uefi.rs

## Purpose
Implements UEFI console stdin, stdout, stderr, and panic output through Simple Text Input/Output protocols.

## Important APIs and Data Structures
Defines `Stdin` with pending surrogate and incomplete UTF-8 state, `Stdout`, `Stderr`, `IncompleteUtf8`, `STDIN_BUF_SIZE = 4`, `is_ebadf`, and `panic_output`.

## Control Flow
`Stdin::read` first drains buffered UTF-8 bytes, then reads one UTF-16 key stroke, combines stored surrogate state, decodes to UTF-8, and buffers partial bytes if the caller's buffer is too small. Output validates the input byte prefix as UTF-8, converts to null-terminated UTF-16, and calls `output_string`. Input waits for key events when `NOT_READY`.

## Dependencies
Uses `r_efi` protocols, UEFI environment accessors for system table and boot services, UTF-16 decoding, and standard io traits.

## Integration Points
Selected by `stdio/mod.rs` for UEFI. `panic_output` is available only when a system table exists.

## Risks
Console protocols are text-oriented, so invalid UTF-8 output is truncated to the valid prefix. Surrogate handling is best effort and reads one character at a time.

## Test and Build Signals
No local tests; UEFI target builds and console runtime tests validate behavior.
