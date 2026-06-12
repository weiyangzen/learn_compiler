# Research: sources/uclibc-ng/libm/arc/fclrexcpt.c

## Purpose
`feclearexcept(int excepts)` clears selected ARC floating-point status flags.

## Important APIs/Data Structures
Primary API is `feclearexcept`'s public fenv function in this file; state is represented by architecture FPCR/FPSR registers and standard `fenv_t`, `femode_t`, or `fexcept_t` objects as applicable.

## Control Flow
Reads FPSR with `_FPU_GETS`, clears the requested bits while preserving unrelated state such as FWE, writes FPSR back, and returns 0.

## Dependencies
Depends on `<fenv.h>` and `<fpu_control.h>` for public fenv types/constants and architecture register access macros. Some functions include `fenv_private.h` for optimized inline helpers or `float.h`/`stdint.h` for operation operands.

## Integration Points
Built by `libm/arc/Makefile.arch` when `UCLIBC_HAS_FENV=y`. It supplies one public fenv function for ARC libm and works with `arc/fenv_private.h` helpers.

## Risks
Correctness depends on ARC `fpu_control.h` register semantics, especially FPCR rounding fields and FPSR exception bits. Several operations do not mask against `FE_ALL_EXCEPT`, so callers must pass valid fenv masks.

## Test/Build Signals
Build signals are successful compilation for the target architecture with fenv enabled and correct linkage into libm. Runtime tests should exercise valid masks, no-op calls, preservation of unrelated register bits, and conformance against expected `<fenv.h>` semantics.
