# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/x86_64/pthreaddef.h

## Purpose
Defines x86_64 NPTL thread stack, TCB alignment, and inline thread-exit ABI details.

## Important APIs/Data Structures
Exposes/implements no standalone runtime symbol. Key macros/constants include `STACK_ALIGN`, `MINIMAL_REST_STACK`, `TCB_ALIGNMENT`, `CURRENT_STACK_FRAME`, `__exit_thread_inline`.

## Control Flow
The preprocessor exposes constants, typedefs, and unions; consumers include this header and compile against fixed sizes rather than executing runtime logic.

## Dependencies
Defines or overrides `STACK_ALIGN`, `MINIMAL_REST_STACK`, `TCB_ALIGNMENT`, `CURRENT_STACK_FRAME`, `__exit_thread_inline`.

## Integration Points
Compiled only for the selected x86_64 sysdeps path and tied into the pthread/NPTL object list by Makefile fragments.

## Risks
Public ABI constants must not drift: changing sizes, alignment, or field ordering can break existing binaries and cross-architecture compatibility.

## Test/Build Signals
Build signals are header self-consistency, ABI size checks, and successful compilation of pthread/semaphore users for the target architecture.
