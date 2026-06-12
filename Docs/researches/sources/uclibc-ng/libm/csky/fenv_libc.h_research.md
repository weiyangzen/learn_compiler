# Research: sources/uclibc-ng/libm/csky/fenv_libc.h

## Purpose

This private CSKY header centralizes bit masks and shifts for floating-point exception enable and cause fields.

## Important APIs and Data Structures

The important constants are `ENABLE_MASK` (`0x0003fU`), `CAUSE_MASK` (`0x3f000U`), `ENABLE_SHIFT` (`0`), and `CAUSE_SHIFT` (`8`). These translate public `FE_*` bits into FPCR enable positions and FPSR cause positions.

## Control Flow

There is no runtime control flow. Including files use the constants to mask, shift, set, clear, or test exception state in CSKY FPU registers.

## Dependencies

It depends only on agreement with CSKY `<fenv.h>` and `<fpu_control.h>` definitions. It has an include guard `_FENV_LIBC_H`.

## Integration Points

The header integrates all CSKY fenv operations that need enable/cause layout, reducing duplicate literals across exception functions and private helpers.

## Risks

A wrong mask or shift corrupts every exception operation on the architecture. The file also assumes public `FE_*` flag positions are directly shiftable into the CSKY register layout.

## Test and Build Signals

Useful signals are CSKY cross-builds of libm with fenv enabled, ABI checks for `fenv_t`, and runtime fenv tests that exercise exception flags, enable masks, rounding modes, `FE_DFL_ENV`, and `FE_NOMASK_ENV` on the relevant FPU generation.
