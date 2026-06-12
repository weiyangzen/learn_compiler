# Research: sources/newlib-cygwin/newlib/libc/machine/arm/sys/fenv.h

## Purpose
Defines ARM-specific floating-point environment types, exception flags, rounding mode constants, and fenv function declarations for newlib.

## Important APIs/Data Structures
Defines `fenv_t` and `fexcept_t` as `int`. Important macros include `FE_INVALID`, `FE_DIVBYZERO`, `FE_OVERFLOW`, `FE_UNDERFLOW`, `FE_INEXACT`, optional `FE_DENORMAL`, `FE_ALL_EXCEPT`, rounding modes, and `FE_DFL_ENV` through `_fe_dfl_env`.

## Control Flow
There is no runtime control flow; the header conditionally includes `FE_DENORMAL` for non-`__SOFTFP__` builds, declares standard fenv functions, and exposes BSD extension functions under `__BSD_VISIBLE`.

## Dependencies
Depends on `<sys/_types.h>`, `<sys/cdefs.h>`, C++ linkage guards, visibility macros, and target floating-point mode macros such as `__SOFTFP__`.

## Integration Points
Included by public `<fenv.h>` paths for ARM newlib targets. Its constants must match the ARM floating-point status/control register layout used by fenv implementations elsewhere.

## Risks
Risks include mismatched bit definitions versus hardware or soft-float behavior, ABI mismatch from changing `fenv_t`, and exposing BSD extension prototypes under the wrong visibility mode.

## Test/Build Signals
Build signals are header compilation in C and C++ modes, with softfp and hard-float configurations. Tests should validate exception masks and rounding mode constants against fenv implementation behavior.
