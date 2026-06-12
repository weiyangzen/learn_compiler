# Research: sources/newlib-cygwin/winsup/cygwin/udis86/udint.h

## Purpose
Provides internal udis86 macros for assertions, decode error propagation, non-standalone gating, and platform-specific 64-bit printf formatting.

## Important APIs/data structures
Defines `UD_ASSERT`, `UDERR`, `UD_RETURN_ON_ERROR`, `UD_RETURN_WITH_ERROR`, `UD_NON_STANDALONE`, and `FMT64`.

## Control flow
Decoder paths expand these macros to mark `u->error`, optionally print debug diagnostics, and return early on decode failures.

## Dependencies
Optionally includes `config.h` outside Cygwin and `assert.h` when debug assertion support is available; assumes `struct ud` has an `error` field.

## Integration points
Included by `udis86.c` and decoder internals, centralizing how decode failures surface through `ud_disassemble` and related APIs.

## Risks
Debug mode assumes stdio diagnostics are available, and `FMT64` must match the compiler and ABI.

## Test/build signals
Builds in debug and non-debug configurations are the main signal; malformed input should set `u->error` and stop decode paths cleanly.
