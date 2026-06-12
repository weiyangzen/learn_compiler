# Research: sources/uclibc-ng/libm/arm/fenv_private.h

## Purpose

This private ARM VFP header provides inline helpers for saving, restoring, testing, and updating the floating-point environment inside libm. It is optimized for internal use where function-call overhead and avoidable FPSCR writes matter.

## Important APIs and Data Structures

Important helpers include `libc_feholdexcept_vfp`, `libc_fesetround_vfp`, `libc_feholdexcept_setround_vfp`, `libc_feholdsetround_vfp`, `libc_feresetround_vfp`, `libc_fetestexcept_vfp`, `libc_fesetenv_vfp`, and `libc_feupdateenv_test_vfp`. The main data structures are `fenv_t` with `__cw`, `struct rm_ctx`, `fpu_control_t`, `_FPU_MASK_EXCEPT`, `_FPU_MASK_RM`, `_FPU_MASK_NZCV`, and `FE_EXCEPT_SHIFT`.

## Control Flow

The helpers read FPSCR, snapshot it into `envp` or `ctx`, mask exception and rounding fields as needed, and write FPSCR only when relevant bits changed. The update path merges current exception flags into a saved environment and calls `feraiseexcept` if the restored enable bits make those flags trapping.

## Dependencies

It depends on `<fenv.h>`, `<fpu_control.h>`, branch prediction macros such as `unlikely`, and ARM VFP FPSCR bit definitions. The public entry points include this header rather than duplicating register-manipulation logic.

## Integration Points

It integrates with ARM fenv entry points and with generic libm code that uses `libc_feholdexcept`, `libc_fesetround`, and related macros for correctly rounded kernels. The `#ifndef __SOFTFP__` aliases expose the VFP helpers as the architecture implementation for double, float, and long double internal paths.

## Risks

Risks center on bit-mask drift: using the wrong FPSCR mask can accidentally modify NZCV condition flags, reserved fields, or exception enables. Because the helpers skip writes when possible, tests must still cover paths where the current FPSCR already matches the target state.

## Test and Build Signals

Useful signals are an ARM uClibc-ng libm build with `UCLIBC_HAS_FENV=y`, fenv conformance tests for all `FE_*` flags and rounding modes, and hardware or emulator runs that cover both VFP-present and no-VFP paths.
