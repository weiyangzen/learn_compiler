# Research: sources/rust/library/std/src/os/xous/ffi.rs

## Purpose
This file implements Xous-specific FFI and syscall shims used by std internals, plus OS string extension re-exports.

## Important APIs/Data Structures
It re-exports Xous definitions and Unix-style OS string traits. Internal APIs include blocking/nonblocking `lend_mut`, `lend`, `scalar`, `blocking_scalar`, `connect`, `try_connect`, `exit`, `do_yield`, unsafe memory mapping helpers, thread creation/join/id helpers, and process limit adjustment.

## Control Flow
Each syscall wrapper prepares RISC-V argument registers, executes `ecall` through inline assembly, then decodes `SyscallResult` values into Rust `Result` types. Message helpers select `SendMessage` or `TrySendMessage` and `InvokeType` variants. Memory helpers convert returned raw addresses and lengths into slices or pass slice pointers back for unmap/update.

## Dependencies
It depends on `core::arch::asm`, Xous `definitions`, `MemoryFlags`, `Connection`, `ServerAddress`, `ThreadId`, `Limits`, and the shared Unix OS string implementation.

## Integration Points
Xous service modules call these helpers to talk to servers. Threading, allocation, time, networking, and process exit paths in the Xous std backend rely on this syscall boundary.

## Risks
Inline assembly register constraints are ABI-critical. Unsafe memory mapping can create aliasing when a virtual address is specified, and unmapping invalidates all outstanding references. `try_into().unwrap()` on connection/address parts assumes prior validation.

## Test/Build Signals
Xous target builds must validate inline assembly syntax and type conversions. Runtime tests need a Xous kernel or emulator to exercise syscall result decoding, memory mapping, thread lifecycle, and nonblocking error behavior.
