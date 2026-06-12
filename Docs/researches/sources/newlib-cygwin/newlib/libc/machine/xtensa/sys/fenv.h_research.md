# Research: sources/newlib-cygwin/newlib/libc/machine/xtensa/sys/fenv.h

## Purpose
`sys/fenv.h` defines the Xtensa target-specific floating-point environment types, exception masks, rounding-mode constants, and prototypes used by Newlib's public `<fenv.h>` layer.

## Important APIs/data structures
The file typedefs `fenv_t` and `fexcept_t` as `unsigned long`. It defines exception bits `FE_DIVBYZERO`, `FE_INEXACT`, `FE_INVALID`, `FE_OVERFLOW`, `FE_UNDERFLOW`, aggregate `FE_ALL_EXCEPT`, rounding modes `FE_TONEAREST`, `FE_TOWARDZERO`, `FE_UPWARD`, `FE_DOWNWARD`, and `FE_DFL_ENV`. It declares the standard functions `feclearexcept`, `fegetexceptflag`, `feraiseexcept`, `fesetexceptflag`, `fetestexcept`, `fegetround`, `fesetround`, `fegetenv`, `feholdexcept`, `fesetenv`, and `feupdateenv`, plus glibc-style `feenableexcept`, `fedisableexcept`, and `fegetexcept`.

## Control flow
This header has no runtime control flow. Its compile-time control flow is limited to include guards and `extern "C"` wrapping for C++ consumers. It also defines internal bit offsets and masks that describe how exception flags, enable bits, and rounding mode are packed inside the Xtensa floating-point status environment.

## Dependencies
The header relies on standard C/C++ compilation context and the public Newlib fenv implementation that provides the declared functions. The internal mask definitions assume Xtensa floating-point control/status register layout compatible with the chosen bit offsets.

## Integration points
Newlib's generic `<fenv.h>` includes or exposes this machine header for Xtensa targets. Floating-point environment source files use the `_FE_*` masks to read, update, and preserve only the relevant bits in the processor floating-point state.

## Risks
Incorrect exception bit values or offsets would make fenv functions report, clear, or enable the wrong conditions. Because `fenv_t` is an `unsigned long`, ABI compatibility depends on the underlying Xtensa implementation using the same storage width. The glibc extension declarations must only be linked when implementations are available.

## Test/build signals
Build signals include successful inclusion from C and C++ and resolved fenv symbols during libc linking. Runtime tests should validate setting and reading each rounding mode, raising and clearing each exception flag, saving/restoring `FE_DFL_ENV`, and extension functions where the target supports exception enables.
