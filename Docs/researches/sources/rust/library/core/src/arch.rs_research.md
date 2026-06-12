# Research: sources/rust/library/core/src/arch.rs

## Purpose
This module exposes architecture intrinsics and assembly-related compiler built-in macros through `core::arch`.

## Important APIs/Data Structures
It re-exports `crate::core_arch::arch::*`. Built-in macros include `asm!`, `naked_asm!`, `global_asm!`, and unstable `return_address!`. Function `breakpoint()` calls the compiler intrinsic for a target-specific debug breakpoint.

## Control Flow
Most entries are compiler built-ins with no Rust body. `breakpoint` directly invokes `core::intrinsics::breakpoint()`. `return_address!` expands to `core::intrinsics::return_address()`.

## Dependencies
It depends on the generated/imported `core_arch` module and compiler support for inline assembly, naked assembly, global assembly, breakpoints, and return-address intrinsics. The module docs are included from stdarch.

## Integration Points
This is the stable public access point for target intrinsics and inline assembly in `core`. It also connects to target-specific implementations maintained in stdarch.

## Risks
Assembly syntax and options are compiler-sensitive. `breakpoint` behavior is target/debugger-specific and normally aborts without debug tooling. `return_address!` is explicitly best-effort, may be wrong, and must not be used for soundness.

## Test/Build Signals
Build signals depend on target architecture and compiler built-in macro support. Example docs use cfgs such as `not(miri)` for behavior that interpreters may not support.
