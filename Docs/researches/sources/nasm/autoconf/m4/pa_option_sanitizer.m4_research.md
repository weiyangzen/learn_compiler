# Research: sources/nasm/autoconf/m4/pa_option_sanitizer.m4

## Purpose
Adds sanitizer-related compile flags when requested.

## Important APIs/data structures
Defines `PA_OPTION_SANITIZER`.

## Control flow
Uses `PA_ARG_ENABLED(sanitizer, ...)` to probe and add `-fno-omit-frame-pointer`, `-fsanitize=address`, and `-fsanitize=undefined`.

## Dependencies
Depends on `PA_ARG_ENABLED` and `PA_ADD_LANGFLAGS`.

## Integration points
Called in `configure.ac` after LTO setup.

## Risks
Sanitizers can conflict with some platforms, linkers, or LTO settings. Runtime sanitizer libraries must be available.

## Test/build signals
`./configure --enable-sanitizer && make && make test` should compile, link, and run with sanitizer instrumentation.
