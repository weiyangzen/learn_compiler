# Research: sources/uclibc-ng/include/fenv.h

## Purpose
`fenv.h` declares ISO C floating-point environment control for uClibc-ng. It exposes exception flags, rounding modes, environment save/restore APIs, and GNU exception-mask extensions.

## Important APIs/data structures
The architecture-provided types are `fenv_t and fexcept_t`, `imported from <bits/fenv.h>. APIs include feclearexcept`, `fegetexceptflag`, `feraiseexcept`, `fesetexceptflag`, `fetestexcept`, `fegetround`, `fesetround`, `fegetenv`, `feholdexcept`, `fesetenv`, `and feupdateenv. GNU mode adds feenableexcept`, `fedisableexcept`, `and fegetexcept. struct rm_ctx` stores an environment plus a boolean update flag for rounding-mode context helpers.

## Control flow
The header imports feature and architecture definitions, declares standard exception, rounding, and environment functions, optionally includes optimized inline implementations from `<bits/fenvinline.h>` under `__OPTIMIZE__`, then exposes GNU extensions under `__USE_GNU`.

## Dependencies
Dependencies are `<features.h>`, `<stdbool.h>`, `<bits/fenv.h>`, `and optionally <bits/fenvinline.h>`. Correct behavior depends on architecture-specific floating-point status register support.

## Integration points
Math library functions, compiler runtime code, and numeric applications include this header to control rounding and exception state. The `rm_ctx` structure is an internal-friendly integration point for code that temporarily changes rounding modes.

## Risks
Floating-point environment behavior is highly architecture-specific. Inline versions must match out-of-line ABI behavior. Code that assumes all exception or rounding macros exist can fail on targets that support only a subset.

## Test/build signals
Compile tests should verify presence of `fenv_t`, `fexcept_t`, and conditional GNU APIs. Runtime tests should clear, raise, and test exceptions; save and restore environments; change rounding modes; and compare inline versus non-inline behavior where available.
