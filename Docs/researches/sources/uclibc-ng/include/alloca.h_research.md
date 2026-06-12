# Research: sources/uclibc-ng/include/alloca.h

## Purpose
This header declares stack allocation via `alloca` and provides libc-internal helpers for extending alloca buffers.

## Important APIs/Data Structures
It declares `void *alloca(size_t)`, maps `alloca(size)` to `__builtin_alloca` under GCC, defines `__MAX_ALLOCA_CUTOFF` for `_LIBC`, provides `extend_alloca` variants based on stack growth direction, and declares `__libc_alloca_cutoff`.

## Control Flow
There is no standalone runtime flow. Macro expansion may allocate a new stack buffer and compare it with the previous buffer to update the tracked length.

## Dependencies
It depends on `<features.h>`, `<stddef.h> for size_t`, `and for internal use <bits/stackinfo.h>`.

## Integration Points
Public users get the standard `alloca` interface. uClibc internals use `extend_alloca` and cutoff logic for bounded stack allocation patterns.

## Risks
`alloca` lifetime is tied to the current stack frame, and excessive sizes can exhaust stack. `extend_alloca` depends on correct stack-growth metadata.

## Test/Build Signals
Compile tests should confirm `alloca` is declared and GCC builds use `__builtin_alloca`. Internal builds validate stackinfo selection.
