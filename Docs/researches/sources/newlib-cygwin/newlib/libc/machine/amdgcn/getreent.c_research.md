# Research: sources/newlib-cygwin/newlib/libc/machine/amdgcn/getreent.c

## Purpose
provides AMDGCN reentrancy storage so libc can access a per-process `_reent` object.

## Important APIs/Data Structures
Functions observed: `__getreent`; target interactions include builtins, register-bound variables, inline `asm`, `write`, and `abort`. Static state includes a marker and a `struct _reent` instance used by `__getreent`.

## Control Flow
`__getreent` lazily initializes the static reentrancy object, calls initialization/cleanup hooks visible in the source, and returns its address on subsequent calls.

## Dependencies
Observed includes: `<reent.h>`, `<stdint.h>`, `<stdlib.h>`, `<unistd.h>`.

## Integration Points
This is the target hook backing `_REENT` usage by malloc, stdio, errno-aware functions, and other newlib reentrant APIs on AMDGCN.

## Risks
Static reentrancy storage can be a concurrency bottleneck or correctness issue if multiple work-items require independent libc state.

## Test/Build Signals
Signals are AMDGCN builds running errno, stdio, malloc, and repeated reentrant libc calls that require initialized `_reent` state.
