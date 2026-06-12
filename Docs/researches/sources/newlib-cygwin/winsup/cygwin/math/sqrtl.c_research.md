# Research: sources/newlib-cygwin/winsup/cygwin/math/sqrtl.c

## Purpose
`sqrtl.c` instantiates the shared square-root template for long double. It is intentionally small: defining `_NEW_COMPLEX_LDOUBLE` selects long-double behavior in the template and then includes `sqrt.def.h`.

## Important APIs/Data Structures
- `_NEW_COMPLEX_LDOUBLE` is the only local configuration macro.
- The included template emits the long-double `sqrtl` implementation through the floating-type macros.
- No standalone functions or data structures are declared in this file beyond the template expansion.

## Control Flow
Compilation defines the long-double selection macro before including `sqrt.def.h`. Runtime control flow is entirely the template's square-root path: classify input, return special values early, and use the target-specific square-root instruction for regular positive values.

## Dependencies
- `sqrt.def.h` supplies all executable code.
- `complex_internal.h` is indirectly required by the template for type and ABI macro selection.
- The actual generated code inherits the template's dependencies on errno, floating classification, and architecture assembly.

## Integration Points
- Contributes the C99 `sqrtl` entry point to the Cygwin/mingw math runtime.
- Shares behavior with other precision variants generated from `sqrt.def.h`.
- Integrates with platform calling conventions for long-double return values.

## Risks
- Any bug in `sqrt.def.h` propagates directly to `sqrtl`.
- Long-double ABI differences are entirely hidden behind macros, so build coverage is needed for both extended-precision and `long double == double` targets.
- The source is too thin to localize fixes without changing the shared template.

## Test/Build Signals
- A successful long-double libm build should prove that `_NEW_COMPLEX_LDOUBLE` maps to valid template macros.
- Tests should compare `sqrtl` against expected long-double results and special-value behavior.
- Cross-architecture builds are important because the implementation is selected in the included file, not here.
