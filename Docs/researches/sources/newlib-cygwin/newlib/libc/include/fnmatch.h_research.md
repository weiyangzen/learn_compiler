# Research: sources/newlib-cygwin/newlib/libc/include/fnmatch.h

## Purpose
This header declares filename pattern matching via `fnmatch` and defines its flags and return code.

## Important APIs/data structures
It defines `FNM_NOMATCH`, standard flags `FNM_NOESCAPE`, `FNM_PATHNAME`, and `FNM_PERIOD`, plus GNU-visible aliases/extensions `FNM_LEADING_DIR`, `FNM_CASEFOLD`, `FNM_IGNORECASE`, and `FNM_FILE_NAME`. It declares `int fnmatch(const char *, const char *, int)`.

## Control flow
There is no runtime flow in the header. Pattern matching behavior is controlled by flags passed to the implementation.

## Dependencies
It includes `sys/cdefs.h` for declaration macros and feature visibility.

## Integration points
Shell-like globbing, path filters, and `glob` implementations can use this API.

## Risks
GNU extension flags are not visible in strict profiles. Path separator and leading-period semantics depend on correct flag handling in the implementation.

## Test/build signals
Tests should cover escaping, slash matching, leading periods, case folding, leading-directory matching, and strict feature-visibility compilation.
