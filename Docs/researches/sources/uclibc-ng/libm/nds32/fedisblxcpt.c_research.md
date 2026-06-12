# Research: sources/uclibc-ng/libm/nds32/fedisblxcpt.c

## Purpose
This file disable selected floating-point exception traps and return the previous enabled mask on `NDS32`. It supplies one piece of the C99/GNU floating-point environment surface for this architecture-specific libm backend.

## Important APIs/Data Structures
Exports `fedisableexcept for exception trap-mask management. Important masks/constants visible here: _FPU_GETCW`, `FE_ALL_EXCEPT`, `_FPU_RESERVED`, `_FPU_SETCW. Includes: fenv.h`, `fenv_libc.h`, `fpu_control.h. Notable implementation terms: _FPU_GETCW`, `_FPU_SETCW`, `FE_ALL_EXCEPT`, `ENABLE_MASK`.

## Control Flow
The routine reads the current enable state, computes the previous enabled mask for the return value, updates only the selected exception-enable bits, and writes the modified control register. It reads the floating-point control/status word with `_FPU_GETCW`; writes the updated control/status word with `_FPU_SETCW`.

## Dependencies
The file depends on `<fenv.h>` for public types and exception constants. Architecture variants also depend on `<fpu_control.h>`, local `fenv_libc.h`, or inline assembly helpers when present in the include list. It assumes the architecture control/status register layout matches the bit masks used in the source.

## Integration Points
This object is linked into libm through the neighboring architecture `Makefile.arch` selection. Public callers reach it through `<fenv.h>` APIs, while libm internals may rely on consistent behavior when math routines temporarily change rounding, mask exceptions, or restore environments.

## Risks
The high-risk area is bit-level compatibility with the hardware floating-point status/control register. Bad masks can clear the wrong sticky flag, leave traps enabled during `feholdexcept`, fail to preserve pending exceptions in `feupdateenv`, or report an enabled exception mask that differs from the hardware.

## Test/Build Signals
Build signals are successful architecture-specific compilation and no duplicate fenv symbols. Runtime signals should cover clearing/testing each `FE_*` flag, setting and reading each rounding mode, saving/restoring `fenv_t`, and update/hold paths that preserve pending exceptions and trap masks.
