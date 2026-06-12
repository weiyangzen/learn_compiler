# Research: sources/rust/library/std/src/sys/stdio/mod.rs

## Purpose
Routes standard input, output, and error implementations to the correct target-specific backend.

## Important APIs and Data Structures
This file re-exports all items from the selected backend module, including `Stdin`, `Stdout`, `Stderr`, `STDIN_BUF_SIZE`, `is_ebadf`, and `panic_output`.

## Control Flow
`cfg_select!` chooses Unix/Hermit/WASI, Windows, SGX, Motor, Solid, TeeOS, Trusty, UEFI, Vexos, Xous, zkVM, or unsupported stdio.

## Dependencies
Depends on target modules under `sys/stdio` and enforces `forbid(unsafe_op_in_unsafe_fn)` at the routing module level.

## Integration Points
Used by higher-level `std::io` global stdio handles and panic output setup.

## Risks
Incorrect cfg ordering can select a weaker unsupported backend or miss a platform-specific implementation. Re-export shape must remain consistent across backends.

## Test and Build Signals
Target matrix builds validate selection. Backend-specific tests exist for Windows.
