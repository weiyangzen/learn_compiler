# Research: sources/uclibc-ng/libm/w_log10.c

## Purpose
- Provides the uClibc libm public wrapper for `log10` (base-10 logarithm) in the `double` family.
- The wrapper preserves historical libm error handling around the fdlibm/glibc core implementation instead of embedding the numerical algorithm here.

## Important APIs/Data Structures
- Public/hidden symbols observed: `log10`.
- Included headers: `<math.h>`, `"math_private.h"`, `<fenv.h>`.
- Numerical backend calls: `__ieee754_log10`, `__kernel_standard`.
- Error-reporting backend calls: `__kernel_standard`.
- Uses `feraiseexcept` when fenv support is enabled to raise the C floating-point exception matching the wrapper-domain failure.

## Control Flow
- The wrapper evaluates the public arguments for exceptional domains relevant to the operation, usually guarded by `_LIB_VERSION != _IEEE_` and `__UCLIBC_HAS_FENV__` where the source needs errno/fenv compatibility.
- If the wrapper detects a non-IEEE domain, pole, overflow, or total-loss case, it raises the appropriate exception and returns the value produced by `__kernel_standard`/typed variants.
- For ordinary inputs it forwards directly to the `__ieee754_*` implementation or the underlying C99 function so normal rounding and NaN propagation come from the core routine.

## Dependencies
- Depends on `math.h` for public prototypes, classification helpers, constants, and fenv-visible declarations.
- Depends on `math_private.h` for fdlibm internals such as `_LIB_VERSION`, hidden symbol macros, and `__kernel_standard`/`__ieee754_*` declarations.
- Conditionally depends on `<fenv.h>` when `__UCLIBC_HAS_FENV__` is configured.

## Integration Points
- Sits at the ABI boundary: callers use the standard libm name, while internal libm callers may use the hidden definition emitted by `libm_hidden_def`.
- Long-double and float variants integrate with the same wrapper policy while selecting typed kernel-standard helpers and precision-specific IEEE backends.

## Risks
- Wrapper condition drift can create mismatches between errno/fenv behavior and the raw IEEE backend.
- NaN, infinity, signed-zero, and boundary inputs near the mathematical domain edge are the highest-risk cases because the wrapper may choose either pass-through or error handling.
- Configuration guards mean behavior can differ between IEEE-only, SVID/POSIX-compatible, and fenv-enabled builds.

## Test/Build Signals
- Build participation is through the uClibc libm source lists and architecture `Makefile.arch` filters; successful compilation depends on the target ABI headers selected by the top-level build.
- Hidden symbol annotations are part of the shared-library ABI hygiene; link tests should confirm the public symbol still resolves while internal calls can bind locally.
- Configuration-sensitive branches should be checked under the relevant `__UCLIBC_*`, long-double, and fenv options.
- Useful behavioral tests are boundary-value tests around the public API plus cross-architecture compilation where the file is architecture-specific.
