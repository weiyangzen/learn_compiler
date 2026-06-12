# Research: sources/rust/library/stdarch/crates/core_arch/src/arm_shared/hints.rs

## Purpose

This file implements shared ARM/AArch64 hint intrinsics from ACLE, including wait, event, yield, and no-op operations. It maps ACLE intrinsic names to LLVM hint intrinsics or inline assembly.

## Important APIs/Data Structures

- Public hint wrappers: `__wfi`, `__wfe`, `__sev`, `__sevl`, `__yield`, and `__nop`.
- LLVM extern `hint(_: i32)` links to `llvm.aarch64.hint` or `llvm.arm.hint` depending on target.
- Hint constants include `HINT_NOP = 0`, `HINT_YIELD = 1`, `HINT_WFE = 2`, `HINT_WFI = 3`, `HINT_SEV = 4`, and `HINT_SEVL = 5`.
- `__nop` uses inline assembly `asm!("nop", options(nomem, nostack, preserves_flags))` instead of the LLVM hint wrapper.

## Control Flow

Each gated hint function calls `hint` with its constant value. `__nop` always emits a `nop` assembly instruction. Availability is controlled with `cfg` expressions matching ACLE and LLVM target-feature requirements for v6/v6k/v6t2/v8, M-class, AArch64, and Arm64EC.

## Dependencies

The file depends on architecture-specific LLVM hint intrinsics, `crate::arch::asm` for `__nop`, and target-feature `cfg` values. It is re-exported through `arm_shared/mod.rs`.

## Integration Points

Both 32-bit ARM and AArch64-family modules receive these APIs through `arm_shared`. The function names match ACLE double-underscore intrinsics, and each is unstable under `stdarch_arm_hints`.

## Risks

- The `cfg` expressions encode subtle differences between ACLE support and LLVM instruction requirements, especially for `__yield` in Thumb modes.
- Hint instructions are advisory; users must not rely on guaranteed low-power or scheduling behavior.
- `__nop` does not call `hint(HINT_NOP)`, so instruction selection differs from the other wrappers by design.

## Test/Build Signals

There are no local tests. Cross-target builds validate that each hint is exposed only when the required target features are present and that the LLVM link names resolve for ARM versus AArch64.
