# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/x86_64/cancellation.S

## Purpose
Provides x86_64 assembly entry points for asynchronous cancellation state changes in `cancellation.S`.

## Important APIs/Data Structures
Exposes/implements no standalone runtime symbol. Key macros/constants include `__pthread_unwind`, `LOAD_PRIVATE_FUTEX_WAIT`.

## Control Flow
Assembly entry points adjust cancellation state in the TCB, check pending cancellation bits, and branch to unwind/cancel handling when asynchronous cancellation must be delivered.

## Dependencies
Includes `<sysdep.h>`, `<tcb-offsets.h>`, `<bits/kernel-features.h>`, `"lowlevellock.h"`. Defines or overrides `__pthread_unwind`, `LOAD_PRIVATE_FUTEX_WAIT`.

## Integration Points
Compiled only for the selected x86_64 sysdeps path and tied into the pthread/NPTL object list by Makefile fragments.

## Risks
Cancellation state is stored in TLS and used around syscalls; wrong single-thread detection or bit handling can either miss required cancellation or cancel at unsafe points.

## Test/Build Signals
Runtime signals should come from NPTL tests covering contention, cancellation, process-shared futexes, timed waits, robust/PI paths where applicable, and architecture assembly compilation.
