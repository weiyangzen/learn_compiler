# Research: sources/uclibc-ng/libpthread/nptl/pthread_atfork.c

## Purpose
Registers pthread atfork handlers with libc's fork-handler registry, associating them with the current DSO handle when available.

## Important APIs/Data Structures
Exports hidden `__pthread_atfork` and public `pthread_atfork`. Uses weak `__dso_handle` and calls `__register_atfork(prepare, parent, child, dso_handle)`.

## Control Flow
The function computes the DSO handle pointer, falling back to NULL when the weak symbol is unavailable or zero, then forwards the three callbacks to libc's atfork registry and returns its result.

## Dependencies
Depends on `pthreadP.h`, `fork.h`, weak DSO-handle support, and libc's atfork registry implementation.

## Integration Points
Connects libpthread registration to fork handling used by libc and dynamic unload cleanup. Thread initialization registers fork generation state separately in `init.c`.

## Risks
Incorrect DSO association can break handler cleanup on library unload. Callback ordering and fork-safety are owned by the registry but depend on correct forwarding here.

## Test/Build Signals
Tests should register handlers, verify prepare/parent/child ordering across fork, and cover shared-library unload behavior where supported.
