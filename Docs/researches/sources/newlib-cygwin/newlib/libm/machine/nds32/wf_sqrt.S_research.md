# Research: sources/newlib-cygwin/newlib/libm/machine/nds32/wf_sqrt.S

## Purpose

`sources/newlib-cygwin/newlib/libm/machine/nds32/wf_sqrt.S` implements the NDS32 hardware `sqrtf` wrapper for `float` inputs using the target FPU square-root instruction and explicit errno handling.

## Important APIs/Data Structures

- Public symbol: `sqrtf`.
- ABI register: input and return value in `$fs0`.
- FPU instruction: `fsqrts`.
- FPCSR helpers: `FMFCSR` and `FMTCSR`.
- Error values: `EDOM` for invalid operation and `ERANGE` for overflow/underflow flags.

## Control Flow

The routine clears cumulative IEEE exception flags in FPCSR, executes the hardware square root, reads FPCSR again, and branches to errno-setting blocks if invalid, overflow, or underflow flags are set. On success it returns directly with the result still in the ABI return register.

## Dependencies

It depends on NDS32 assembler syntax, FPU control/status register instructions, `_impure_ptr` for reentrant Newlib errno storage, and configure/build guards that include it only for suitable FPU extensions.

## Integration Points

The NDS32 `Makefile.inc` adds this file to libm when `HAS_NDS32_FPU_DP` or `HAS_NDS32_FPU_SP` is true, overriding generic sqrt wrappers for hardware-capable targets.

## Risks

The routine hard-codes errno numbers 33 and 34 and assumes Newlib's `struct _reent` errno field at `_impure_ptr`. FPCSR flag decoding must match NDS32 hardware, and clearing cumulative flags may interact with callers expecting sticky state preservation.

## Test/Build Signals

Build signals include assembly only in matching SP/DP FPU builds. Runtime tests should cover negative inputs, underflow/overflow flag behavior, NaNs, infinities, signed zeros, and errno propagation through `_impure_ptr`.
