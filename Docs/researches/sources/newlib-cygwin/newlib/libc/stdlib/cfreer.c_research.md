# Research: sources/newlib-cygwin/newlib/libc/stdlib/cfreer.c

## Purpose
`cfreer.c` compiles the historical `cfree` compatibility implementation from the shared malloc body.

## Important APIs/Data Structures
It defines `DEFINE_CFREE` and includes `_mallocr.c`, enabling the `cfree` section when supported by configuration.

## Control Flow
There is no local runtime flow. `_mallocr.c` emits a `cfree` function that delegates to the normal free path for non-Cygwin, compatible configurations.

## Dependencies
It depends on `_mallocr.c`, `DEFINE_CFREE`, and allocator configuration such as `__CYGWIN__`, `_LIBC`, and `_REENT_ONLY`.

## Integration Points
This wrapper supplies legacy `cfree` behavior for platforms that expose it with calloc/free APIs.

## Risks
The symbol is intentionally omitted for some configurations. Compatibility callers rely on it behaving exactly like `free`.

## Test/Build Signals
Build should include or omit `cfree` according to configuration. Runtime behavior should match freeing the same pointer through `free`.
