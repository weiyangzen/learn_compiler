# Research: sources/rust/library/std/src/sys/stdio/solid.rs

## Purpose
Implements output-only stdio for SOLID ASP3, with stdin inherited from the unsupported backend.

## Important APIs and Data Structures
Aliases `Stdin` to unsupported stdin, defines `Stdout`, aliases `Stderr = Stdout`, and exports `STDIN_BUF_SIZE`, `is_ebadf`, and `panic_output`.

## Control Flow
`Stdout::write` calls `SOLID_LOG_write` and reports the full buffer length as written. `flush` is a no-op. `panic_output` writes to stderr/stdout.

## Dependencies
Depends on `crate::sys::pal::abi` and the local unsupported stdio module.

## Integration Points
Selected by `stdio/mod.rs` for `target_os = "solid_asp3"`.

## Risks
The write call ignores any platform-side failure indication. Stdin is EOF-like unsupported behavior.

## Test and Build Signals
No local tests; target builds validate ABI linkage.
