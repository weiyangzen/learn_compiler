# Research: sources/newlib-cygwin/winsup/cygwin/math/sqrt.def.h

## Purpose
`sqrt.def.h` is a type-parametric square-root implementation template from mingw-w64. The including file selects the floating type through macros from `complex_internal.h`, allowing one body to produce ABI-specific `sqrt` variants such as the long-double wrapper in `sqrtl.c`.

## Important APIs/Data Structures
- `__FLT_ABI(sqrt)(__FLT_TYPE x)` is the generated exported square-root function for the selected type.
- `__FLT_TYPE`, `__FLT_CST`, `__FLT_NAN`, and `__FLT_HUGE_VAL` abstract the target floating type and constants.
- `fpclassify()` and `signbit()` drive special-value handling before reaching architecture assembly.
- On ARM, `__fsqrt_internal()` is declared and defined through inline assembly as a compiler-bug workaround.

## Control Flow
The function classifies the input first. NaN returns itself, negative zero returns `-0.0`, finite negative values set `errno = EDOM` and return a negative NaN, positive zero returns positive zero, infinity returns the type's huge value, and one returns one. For ordinary positive inputs, architecture-specific assembly computes the square root: ARM uses an out-of-line helper, x86 and x86_64 use x87 `fsqrt`, and platforms where `long double` equals `double` use a floating-point-register `fsqrt` form. Unsupported configurations stop at preprocessing with `#error`.

## Dependencies
- `complex_internal.h` supplies the type-selection macros and floating constants.
- `<errno.h>` supplies `errno` and `EDOM`.
- C math classification macros are expected through the included floating support headers.
- The generated code depends on target architecture macros such as `__arm__`, `_X86_`, `__i386__`, `_AMD64_`, `__x86_64__`, and `__SIZEOF_LONG_DOUBLE__`.

## Integration Points
- Included directly by concrete source files such as `sqrtl.c`.
- Provides a libm-compatible `sqrt` symbol variant through the `__FLT_ABI` macro.
- Relies on Cygwin/mingw runtime math ABI conventions for returning extended precision values.
- Uses hardware floating-point instructions rather than delegating to a generic software routine.

## Risks
- The ARM branch calls `__fsqrt_internal(x)` but does not visibly assign its result to `res`, so this template is sensitive to calling-convention and compiler behavior.
- x87 `fsqrt` behavior depends on the active FPU environment for precision and exceptions.
- Negative finite handling returns `-__FLT_NAN`, which may differ in NaN sign payload expectations across platforms.
- Unsupported architecture or long-double formats fail at compile time.

## Test/Build Signals
- Builds should cover every concrete include mode, especially long double.
- Architecture builds should verify that the correct assembly branch is selected.
- Math tests should include NaN, negative finite values, signed zero, infinity, one, and ordinary positive inputs.
- Conformance tests should check `errno` on negative finite inputs and preservation of signed zero.
