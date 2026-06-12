# Research: sources/nasm/autoconf/m4/pa_add_headers.m4

## Purpose
Checks headers once and adds found headers to Autoconf's default include block.

## Important APIs/data structures
Defines helper `_PA_ADD_HEADER` and public `PA_ADD_HEADERS(headers...)`.

## Control flow
For each header, calls `AC_CHECK_HEADERS_ONCE`; if the cached result is yes, appends `#include <header>` to `ac_includes_default`.

## Dependencies
Uses `AC_CHECK_HEADERS_ONCE` and `PA_SHSYM` to read sanitized cache variable names.

## Integration points
Used by `configure.ac` for headers needed by subsequent probes, such as `string.h`, `stdarg.h`, and `inttypes.h`.

## Risks
Adding headers to `ac_includes_default` changes later test program context and can hide missing direct includes.

## Test/build signals
Config logs should show header checks once, and later probes should compile without missing declarations caused by omitted default includes.
