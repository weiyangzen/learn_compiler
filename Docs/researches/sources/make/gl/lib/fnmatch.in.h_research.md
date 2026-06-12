# Research: sources/make/gl/lib/fnmatch.in.h

## Purpose
Template/header for the vendored `fnmatch` interface used by GNU Make and gnulib-generated headers.

## Important APIs/data structures
Defines flags `FNM_PATHNAME`, `FNM_NOESCAPE`, `FNM_PERIOD`, GNU aliases/extensions `FNM_FILE_NAME`, `FNM_LEADING_DIR`, `FNM_CASEFOLD`, return values `FNM_NOMATCH` and optionally `FNM_NOSYS`, plus the `fnmatch` prototype.

## Control flow
The header uses include guards, C++ linkage guards, `#undef` of system-provided conflicting macros, and feature-test conditionals around GNU extension flags.

## Dependencies
Consumed by gnulib header generation and C sources that include `<fnmatch.h>` from GNU Make's configured include path.

## Integration points
Pairs with `fnmatch.c` and supplies the constants used by `glob.c` and archive wildcard handling.

## Risks
Macro values must remain compatible with the implementation and callers.  Feature-test conditionals can hide GNU extension flags if `_GNU_SOURCE` is not set before inclusion.

## Test/build signals
Successful compilation of `fnmatch.c`, `glob.c`, and archive code using the generated header validates declarations.  API tests should confirm each flag maps to expected matcher behavior.
