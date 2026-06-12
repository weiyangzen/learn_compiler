# Research: sources/newlib-cygwin/newlib/libc/machine/amdgcn/mlock.c

## Purpose
implements AMDGCN heap growth through `sbrk` and provides malloc locking around the target heap.

## Important APIs/Data Structures
Important APIs are `sbrk`, `__malloc_lock`, and `__malloc_unlock`. Data structures include `struct heap`, static heap pointers, the spin lock word, lock owner id, and recursive lock count.

## Control Flow
`sbrk` lazily discovers heap bounds from kernel arguments, checks for exhaustion, advances the heap pointer, and reports `ENOMEM` through real `errno`. The malloc lock path supports recursive locking by the same reentrancy object and spins with `__sync_lock_test_and_set` plus `s_sleep` until available.

## Dependencies
Observed includes: `<errno.h>`, `<reent.h>`, `<stdint.h>`, `<stdlib.h>`. It also depends on AMDGCN kernel-argument layout and either `__builtin_gcn_kernarg_ptr` or inline assembly reading `s[8:9]`.

## Integration Points
This file connects newlib allocation routines to AMDGCN-provided heap memory and supplies the locking hooks malloc expects.

## Risks
Heap-bound calculations, kernarg offsets, and lock ownership checks are target-critical. Errors can cause memory corruption, false `ENOMEM`, deadlock, or aborts during nested allocation.

## Test/Build Signals
Signals are allocation stress tests on AMDGCN, including exhaustion behavior, recursive allocation paths, and concurrent wavefront malloc/free usage.
