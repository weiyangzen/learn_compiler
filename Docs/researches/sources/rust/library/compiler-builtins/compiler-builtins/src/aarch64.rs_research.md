# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/aarch64.rs

## Purpose
This file provides an AArch64 stack probing helper for Windows GNU and UEFI targets.

## Important APIs/Data Structures
It defines a naked `extern "custom"` intrinsic `__chkstk` under `cfg(any(all(windows, target_env = "gnu"), target_os = "uefi"))`.

## Control Flow
The naked assembly aligns, derives a byte count from `x15`, walks downward from the current stack pointer in 4096-byte steps, touches each page with `ldr xzr, [x17]`, and returns.

## Dependencies
It depends on the crate `intrinsics!` macro and `core::arch::naked_asm!`.

## Integration Points
The symbol satisfies stack probing expectations for AArch64 Windows GNU/UEFI codegen where large stack allocations require guard-page probing.

## Risks
Because the function is naked and custom ABI, register usage and stack assumptions must exactly match caller expectations. Incorrect page stride or count interpretation can cause stack guard faults or missed probes.

## Test/Build Signals
Coverage is target-specific and mostly comes from cross-target builds and symbol-check ensuring `__chkstk` is present without conflicting symbols.
