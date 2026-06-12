# Research: sources/rust/library/std/src/sys/stdio/motor.rs

## Purpose
Implements Motor OS stdio and process child fd conversion traits.

## Important APIs and Data Structures
Defines `Stdin`, `Stdout`, `Stderr`, `STDIN_BUF_SIZE`, `panic_output`, `is_ebadf`, and many fd trait impls for `process::Stdio`, `ChildStdin`, `ChildStdout`, and `ChildStderr`.

## Control Flow
`Stdin::read` delegates to `moto_rt::fs::read`; stdout/stderr writes and flushes delegate to `moto_rt::fs`. Process stdio conversions wrap or unwrap `OwnedFd` and `FileDesc` through standard `AsFd`, `AsRawFd`, `IntoRawFd`, and `From` traits.

## Dependencies
Depends on `moto_rt`, Motor fd constants, `map_motor_error`, and standard OS fd traits.

## Integration Points
Selected by `stdio/mod.rs` for Motor. The fd trait impls integrate Motor process pipes with public `std::process` extension APIs.

## Risks
`is_ebadf` currently returns true for all errors, which can hide distinctions. The child stream conversions assume provided fds point to appropriate close-on-exec pipes.

## Test and Build Signals
No local tests; Motor builds validate trait coverage and runtime stdio behavior.
