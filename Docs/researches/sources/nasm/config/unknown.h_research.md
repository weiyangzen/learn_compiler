# Research: sources/nasm/config/unknown.h

## Purpose
Defines conservative fallback compiler configuration for unknown compilers.

## Important APIs/data structures
Only handles `inline` and `restrict`, defining them away if not already available.

## Control flow
Pure preprocessor guards check whether `inline` and `restrict` are already defined, then provide empty definitions.

## Dependencies
Used by NASM's compiler configuration selection when no richer generated or compiler-specific config is available.

## Integration points
Provides a last-resort path that lets core headers parse on limited C compilers, at the cost of disabling optimization and aliasing annotations.

## Risks
Assuming the worst can reduce optimization and may mask missing feature definitions required by modern code. It does not define headers, functions, or endian capabilities.

## Test/build signals
Validation is mostly compile-only on unusual compilers. Any code path requiring configured feature macros should have fallback implementations tested.
