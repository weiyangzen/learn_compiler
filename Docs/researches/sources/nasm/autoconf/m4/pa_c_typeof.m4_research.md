# Research: sources/nasm/autoconf/m4/pa_c_typeof.m4

## Purpose
Detects whether the C compiler supports `typeof` or a compatible spelling.

## Important APIs/data structures
Defines `PA_C_TYPEOF`. Candidate spellings include `typeof`, `__typeof`, `__typeof__`, `decltype`, `__decltype`, `__decltype__`, and `_Decltype`.

## Control flow
Caches the first spelling that compiles in a small test function. If found, defines `HAVE_TYPEOF` and optionally maps `typeof` to the detected alternate spelling.

## Dependencies
Uses `AC_CACHE_CHECK`, `AC_COMPILE_IFELSE`, `AC_LANG_SOURCE`, and `AC_DEFINE`.

## Integration points
Called near the end of `configure.ac` after warning flags are added, ensuring type-expression helpers can be used by NASM headers.

## Risks
Some spellings may exist in C++ but not C; the probe is C-oriented. Warning flags can affect whether an otherwise valid construct is accepted.

## Test/build signals
`config.h` should define `HAVE_TYPEOF` and possibly `typeof` on compilers with an alternate spelling; code using `typeof` should compile.
