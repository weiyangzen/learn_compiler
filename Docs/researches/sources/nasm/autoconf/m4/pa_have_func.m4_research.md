# Research: sources/nasm/autoconf/m4/pa_have_func.m4

## Purpose
Checks for functions, macros, builtins, or intrinsics using real declarations and optional headers.

## Important APIs/data structures
Defines helper `_PA_HAVE_FUNC_INCLUDE` and public `PA_HAVE_FUNC([func_name ...][,arguments [,headers [,return_type]]])`.

## Control flow
Optionally checks headers, builds a link test using default includes plus found candidate headers, invokes the function with provided arguments, caches yes/no, and defines a sanitized `HAVE_*` macro on success.

## Dependencies
Uses `PA_CSYM`, `AC_CHECK_HEADERS_ONCE`, `AC_LINK_IFELSE`, and Autoconf cache helpers.

## Integration points
Used throughout `configure.ac` for compiler builtins, endian helpers, bit scan intrinsics, and macro-like functions.

## Risks
Header-conditional includes depend on prior header cache results. Link tests may be too strong for compiler builtins that compile but do not require linking.

## Test/build signals
Config logs and generated `HAVE_*` macros should match platform capabilities; fallback code should compile when checks fail.
