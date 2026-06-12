# Research: sources/newlib-cygwin/newlib/libc/include/tgmath.h

## Purpose
This C99 type-generic math header maps common math and complex function names to float, double, long double, or complex variants based on argument types. It implements the standard `<tgmath.h>` macro dispatch layer using compiler generic-selection facilities.

## Important APIs/Data Structures
Internal dispatch macros include `__tg_type`, `__tg_type3`, `__tg_type_corr`, `__tg_integer`, `__tg_is_complex`, `__tg_impl_simple`, `__tg_impl_full`, `__tg_simple`, `__tg_simple2`, `__tg_simplev`, and `__tg_full`. Public macro wrappers cover functions such as `acos`, `asin`, `atan`, `cos`, `sin`, `exp`, `log`, `pow`, `sqrt`, `fabs`, real-only functions like `atan2`, `cbrt`, `fma`, `round`, and complex helpers such as `carg`, `cimag`, `conj`, `cproj`, and `creal`.

## Control Flow
Macro expansion uses `__builtin_choose_expr`, `__builtin_types_compatible_p`, `__typeof`, and related dispatch tests to choose the proper function expression without runtime branching. It undefines `log2` before redefining type-generic wrappers.

## Dependencies
It includes `complex.h` and `math.h`, and depends on compiler support for GNU-style type introspection/generic selection. It relies on the underlying real and complex math functions being declared.

## Integration Points
User code includes this header to call standard math names with type-generic behavior. It integrates with Newlib's `math.h` and `complex.h` declarations and the compiler's overload-like macro machinery.

## Risks
Type-generic macros can evaluate arguments in subtle contexts and may interact poorly with function pointers, macro suppression, or non-GNU compilers. Dispatch correctness for integer arguments and mixed real/complex arguments is critical.

## Test/Build Signals
Compile tests should assert selected return types for float, double, long double, integer, and complex inputs. Runtime tests should compare selected functions against explicit `f`, default, `l`, and `c` variants for representative operations.
