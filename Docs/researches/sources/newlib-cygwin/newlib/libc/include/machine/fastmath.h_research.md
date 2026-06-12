# Research: sources/newlib-cygwin/newlib/libc/include/machine/fastmath.h

## Purpose
This machine header conditionally redirects selected math functions to NEC V70-specific fast assembly implementations.

## Important APIs/data structures
Under `__sysvnecv70_target`, it declares `fast_sin`, `fast_cos`, `fast_tan`, inverse trig, hyperbolic, absolute, square-root, exponential, and logarithm functions for both `double` and `float`. It then macro-remaps names such as `sin`, `sqrt`, `log10`, `sinf`, and `sqrtf` to the fast variants.

## Control flow
All declarations and macro overrides are inside a single `#ifdef __sysvnecv70_target` block. On all other targets the header has no effect.

## Dependencies
It assumes the `EXFUN` declaration macro is already available from Newlib's ANSI support headers. It is included by `math.h`.

## Integration points
`math.h` includes this file after declaring the standard math API, allowing target-specific overrides of function names. The assembly implementations must exist in the corresponding machine library for the target.

## Risks
Macro redirection can change function-address semantics and interfere with code that expects the standard symbols. Missing assembly implementations or mismatched prototypes would create link or ABI failures.

## Test/build signals
Target builds for `__sysvnecv70_target` should link math users successfully and exercise both double and float functions. Non-NEC builds should show no macro remapping from this header.
