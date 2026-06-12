# Research: sources/newlib-cygwin/newlib/libm/common/math_config.h

## Purpose
`math_config.h` configures the newer libm algorithms. It centralizes feature switches, bit-cast helpers, rounding/evaluation utilities, error-helper declarations, and table structure declarations.

## Important APIs/Data Structures
Key macros include `WANT_ROUNDING`, `WANT_ERRNO`, `WANT_ERRNO_UFLOW`, `_IEEE_`, `_POSIX_`, `HAVE_FAST_ROUND`, `HAVE_FAST_FMA`, `TOINT_INTRINSICS`, `NOINLINE`, `likely`, `unlikely`, and `HIDDEN`. Inline helpers include `asuint`, `asfloat`, `asuint64`, `asdouble`, signaling-NaN checks, optimization barriers, force-evaluation helpers, and `eval_as_*`. The header declares `__math_*` error functions and table structs for exp, log, log2, pow, and float variants.

## Control Flow
Most behavior is compile-time selection. Architecture macros choose fast rounding/FMA paths. `_IEEE_LIBM` controls whether errno support is disabled. Inline functions implement bit conversions and force-evaluation side effects used by special-case math paths.

## Dependencies
The header includes `<math.h>` and `<stdint.h>`, and depends on compiler/target macros such as `__GNUC__`, `__CYGWIN__`, `__aarch64__`, ARM FMA flags, and RISC-V floating-point feature macros.

## Integration Points
All newer Arm-derived common math implementations include this header. The table struct declarations must match the corresponding data files, and the error-helper declarations must match `math_err.c` and `math_errf.c`.

## Risks
Incorrect target feature detection can select an algorithm path unsupported by the compiler or hardware. Errno and rounding policy macros change observable math behavior. Hidden visibility is disabled on Cygwin/PE-COFF, affecting symbol visibility assumptions.

## Test/Build Signals
Signals include successful compilation across architectures with and without FMA, `_IEEE_LIBM` builds omitting errno behavior, and math tests under multiple rounding modes. Link failures for `__math_*` or `__*_data` symbols indicate mismatches with implementation files.
