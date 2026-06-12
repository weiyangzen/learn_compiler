# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/sparc/pt-machine.h

## Purpose
Defines architecture-specific LinuxThreads machine primitives for `sparc`.

## Important APIs/Data Structures
Important primitives/macros include `_PT_MACHINE_H`, `PT_EI`, `MEMORY_BARRIER`, `CURRENT_STACK_FRAME`, `THREAD_SELF`, `INIT_THREAD_SELF`, `THREAD_GETMEM`, `THREAD_GETMEM_NC`, `THREAD_SETMEM`, `THREAD_SETMEM_NC`, `FLOATING_STACKS`, `ARCH_STACK_MAX_SIZE`, `__compare_and_swap`, `_pthread_descr_struct`. These cover atomic test-and-set or compare-and-swap, memory barriers, current stack-frame discovery, and optional stack behavior hints.

## Control Flow
Higher-level locks and thread-management code invoke these primitives for atomic state changes and stack inspection. Inline assembly performs the CPU-specific operation and returns state to portable pthread code.

## Dependencies
Depends on the target CPU instruction set, compiler inline assembly constraints, ABI word size, and LinuxThreads lock/descriptor expectations.

## Integration Points
Architecture abstraction beneath LinuxThreads mutexes, spinlocks, stack handling, and low-level scheduler interactions.

## Risks
Incorrect barriers, constraints, or stack-frame assumptions can cause rare SMP races, broken locking, or invalid descriptor/stack calculations.

## Test/Build Signals
Build LinuxThreads for the target architecture and stress mutexes, spinlocks, thread creation, cancellation, and stack handling on that ABI.
