# Research: sources/newlib-cygwin/newlib/libc/reent/impure.c

## Purpose
Defines the default global impure/reentrant data object and pointer when reent state is not thread-local.

## Important APIs/Data Structures
`_impure_data`, `_impure_ptr`, optional Cygwin alias `reent_data`, and weak `__sf` reference under `_REENT_SMALL`.

## Control Flow
At load time the file statically initializes `_impure_data` with `_REENT_INIT` and points `_impure_ptr` at it; no runtime function flow is present.

## Dependencies
`reent.h`, `_REENT_THREAD_LOCAL`, `_REENT_SMALL`, Cygwin alias support, and newlib impure data attributes.

## Integration Points
Supplies the backing object used by non-reentrant libc APIs and `_REENT` when thread-local reent is not configured.

## Risks
Incorrect attributes or aliases affect ABI and memory placement. The file is intentionally excluded under `_REENT_THREAD_LOCAL`, so alternate TLS state must be provided elsewhere.

## Test/Build Signals
Build signals are symbol presence/absence for `_impure_data` and `_impure_ptr` under TLS vs non-TLS builds, and Cygwin alias resolution where enabled.
