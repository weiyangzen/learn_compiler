# Research: sources/newlib-cygwin/newlib/libc/machine/aarch64/sys/fenv.h

## Purpose
defines the AArch64 public floating-point environment types, exception constants, rounding constants, register access macros, and extension prototypes.

## Important APIs/Data Structures
Typedefs observed: `fenv_t`, `fexcept_t`. Macros observed: `FE_ALL_EXCEPT`, `FE_DFL_ENV`, `FE_DIVBYZERO`, `FE_DOWNWARD`, `FE_INEXACT`, `FE_INVALID`, `FE_OVERFLOW`, `FE_TONEAREST`, `FE_TOWARDZERO`, `FE_UNDERFLOW`, `FE_UPWARD`, `_ENABLE_MASK`, `_FENV_H_`, `_FPUSW_SHIFT`, `_ROUND_MASK`, `_ROUND_SHIFT`, `__cygwin_fenv_static`, `__fenv_static`, and 4 more. Functions/prototypes observed: `fedisableexcept`, `feenableexcept`, `fegetexcept`, `fegetprec`, `fesetprec`.

## Control Flow
Compile-time declarations set the ABI; inline behavior is delegated by including `machine/fenv-fp.h` after defining FPCR/FPSR access and mask constants.

## Dependencies
Observed includes: `<sys/_types.h>`. It depends on machine integer types and AArch64 register access through inline assembly macros.

## Integration Points
This file is the target-specific backing for standard `<fenv.h>` on AArch64 and coordinates with `machine/fenv-fp.h`.

## Risks
The exception and rounding constants are part of the ABI. Incorrect masks break both inline functions and any compiled code that stores `fenv_t`/`fexcept_t`.

## Test/Build Signals
Build and runtime signals are fenv conformance tests that manipulate FPCR/FPSR and verify all declared exception and rounding APIs.
