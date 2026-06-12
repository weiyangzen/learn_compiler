# Research: sources/newlib-cygwin/newlib/libc/include/machine/_default_types.h

## Purpose
This header derives Newlib's internal fixed-width, least-width, fast-width, pointer-width, and maximum-width integer typedefs from compiler predefined type macros or from `<limits.h>` fallbacks. It is the lowest-level integer ABI selection point used before public `<stdint.h>` names are exposed.

## Important APIs/data structures
The file defines internal typedefs such as `__int8_t`, `__uint8_t`, `__int16_t`, `__uint16_t`, `__int32_t`, `__uint32_t`, `__int64_t`, `__uint64_t`, the `__int_least*_t` and `__int_fast*_t` families, `__intptr_t`, `__uintptr_t`, `__intmax_t`, and `__uintmax_t`. Marker macros such as `___int32_t_defined` record which widths were successfully resolved.

## Control flow
Preprocessor flow starts by choosing `__EXP(x)` based on GCC version, then probes width macros such as `LONG_MAX`, `INT_MAX`, and `__LONG_LONG_MAX__`. Each typedef family prefers compiler-provided `__INT*_TYPE__` and `__UINT*_TYPE__` macros, then falls back to candidate C base types whose limits match the required width.

## Dependencies
It includes `<sys/features.h>` and conditionally `<limits.h>`. It depends heavily on compiler predefined macros and on target macros such as `__SPU__`.

## Integration points
`machine/_types.h`, `sys/_stdint.h`, `stdint.h`, and `stdatomic.h` consume these internal names. Any target-specific type override must remain compatible with these typedefs because they feed public ABI-visible integer aliases.

## Risks
Incorrect limit detection changes public integer widths, which can silently break ABI, structure layout, varargs formatting assumptions, and atomic typedefs. The fallback branches are especially sensitive on unusual targets with non-8-bit chars or non-standard integer ranks.

## Test/build signals
Good signals are successful preprocessing of `<stdint.h>`, compile checks for `sizeof(intN_t)` and `sizeof(uintptr_t)`, and target builds that include `<stdatomic.h>`. Warnings about duplicate typedefs or missing `___int*_t_defined` markers indicate a broken type-selection path.
