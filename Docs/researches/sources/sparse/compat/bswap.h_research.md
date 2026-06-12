# Research: sources/sparse/compat/bswap.h

## Purpose
This header provides portable byte-swap helpers for 16-, 32-, and 64-bit integers.

## Important APIs/data structures
It defines `bswap16`, `bswap32`, and `bswap64` either as compiler builtins or static inline fallback functions. Feature macros detect GCC and Clang versions with builtin support.

## Control flow
Preprocessor checks select builtin or fallback implementation. Fallbacks compose shifts and masks.

## Dependencies
It depends on compiler version macros and `<stdint.h>` for fallback integer types.

## Integration points
`builtin.c` uses these helpers to fold `__builtin_bswap*` calls.

## Risks
Version-based builtin detection may miss compilers that support builtins without matching GCC/Clang macros. Fallback expressions rely on unsigned fixed-width behavior.

## Test/build signals
Builtin constant-folding validation for byte swaps and compilation across compiler versions are the main signals.
