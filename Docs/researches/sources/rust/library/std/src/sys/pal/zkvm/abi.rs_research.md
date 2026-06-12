# Research: sources/rust/library/std/src/sys/pal/zkvm/abi.rs

## Purpose

This file declares ABI constants and imported syscall symbols for the experimental RISC Zero zkVM platform. It avoids depending directly on an external platform crate while giving std access to host-provided zkVM syscalls.

## Important APIs/Data Structures

Important items are `DIGEST_WORDS`, the `fileno` constants for standard descriptors and journal output, and the extern functions `sys_halt`, `sys_output`, `sys_sha_compress`, `sys_sha_buffer`, `sys_rand`, `sys_panic`, `sys_log`, `sys_cycle_count`, `sys_read`, `sys_write`, `sys_getenv`, `sys_argc`, `sys_argv`, `sys_alloc_words`, and `sys_alloc_aligned`.

## Control Flow

There is no Rust-side control flow in this file. It declares the functions that other zkVM std modules can call through `unsafe extern "C"` bindings.

## Dependencies

The file depends only on Rust FFI types and the external linker/runtime supplying symbols with the declared signatures.

## Integration Points

`pal/zkvm/mod.rs` exposes this as `abi`. Files implementing I/O, allocation, environment, randomness, hashing, or panic/log support for zkVM call these imported syscalls.

## Risks

All safety depends on ABI stability and exact agreement with `risc0-zkvm-platform`. Pointer, length, alignment, and descriptor contracts are unchecked by Rust. A signature drift would compile but fail at link time or corrupt runtime behavior.

## Test/Build Signals

Build signals are successful linking against the zkVM platform symbols. Runtime tests should cover stdin/stdout/stderr/journal descriptors, SHA helpers, env and argv buffers, allocation alignment, panic/log behavior, and cycle-count availability.
