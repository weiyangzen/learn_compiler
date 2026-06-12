# Research: sources/newlib-cygwin/libgloss/sparc/libsys/cerror.S

## Purpose
This file implements errno handling for SPARC libsys syscall stubs and owns the shared current-break pointer used by `sbrk.S`.

## Important APIs/Data Structures
It defines global `errno`, private `cerror`, private `cerror_r`, and private `curbrk`. `curbrk` is initialized to `end` or private `end` depending on `SVR4`.

## Control Flow
`cerror` stores `%o0` into global `errno`, returns `-1` in `%o0`, and returns to the syscall caller. `cerror_r` stores the error into the reentrant structure pointer passed in `%o1`. Data setup initializes `curbrk` for heap management.

## Dependencies
It includes `syscallasm.h` and depends on the assumption, noted in the source, that errno is the first member of `struct _reent` for reentrant error storage.

## Integration Points
All generated libsys syscall wrappers branch here on carry-set error. `sbrk.S` also depends on `curbrk` for heap state.

## Risks
The errno layout assumption is fragile. `curbrk` is four bytes even where pointer size may differ, as the comment notes, so 64-bit environments need careful validation.

## Test/Build Signals
Build signals are link resolution from generated stubs and `sbrk.S`. Runtime tests should force failing syscalls and verify both global and reentrant errno paths.
