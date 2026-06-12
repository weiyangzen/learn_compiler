# Research: sources/uclibc-ng/libm/sincos.c

## Purpose
- Provides convenience `sincos`, `sincosf`, `and optionally sincosl` entry points that compute sine and cosine for one argument and store both results through output pointers.
- This file is intentionally thin; it centralizes the GNU-style combined API while reusing existing `sin`/`cos` implementations.

## Important APIs/Data Structures
- Public/hidden symbols observed: `libm_hidden_proto`, `libm_hidden_def`, `sincos`, `sincosf`, `sincosl`.
- Included headers: `<features.h>`, `<math.h>`.
- The only data flow is through caller-provided output pointers `s` and `c`; there is no persistent state.

## Control Flow
- Each function calls the precision-matched sine routine, stores it through `*s`, then calls the precision-matched cosine routine and stores it through `*c`.
- The long-double version is compiled only when long-double math is enabled and not explicitly disabled.
- Exception and NaN behavior are inherited from the underlying sine and cosine calls.

## Dependencies
- Depends on `<features.h>` for feature configuration and `<math.h>` for public prototypes.
- Depends on hidden libm prototype/definition macros for internal binding.

## Integration Points
- Connects GNU-compatible combined trigonometric APIs to the existing scalar libm trigonometric implementations.
- Long-double availability follows the same `__UCLIBC_HAS_LONG_DOUBLE_MATH__` and `__NO_LONG_DOUBLE_MATH` gates as the rest of libm.

## Risks
- Null output pointers are not checked, matching low-level C library expectations but requiring callers to pass valid storage.
- Computing sine and cosine separately can raise exceptions or perform argument reduction twice, so tests should not assume a fused algorithm.
- Configuration drift in long-double gates can expose or hide `sincosl` unexpectedly.

## Test/Build Signals
- Build participation is through the uClibc libm source lists and architecture `Makefile.arch` filters; successful compilation depends on the target ABI headers selected by the top-level build.
- Hidden symbol annotations are part of the shared-library ABI hygiene; link tests should confirm the public symbol still resolves while internal calls can bind locally.
- Configuration-sensitive branches should be checked under the relevant `__UCLIBC_*`, long-double, and fenv options.
- Useful behavioral tests are boundary-value tests around the public API plus cross-architecture compilation where the file is architecture-specific.
