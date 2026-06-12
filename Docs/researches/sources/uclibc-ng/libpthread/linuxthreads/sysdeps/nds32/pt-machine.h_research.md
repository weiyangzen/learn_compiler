# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/nds32/pt-machine.h

## Purpose
Provides NDS32 machine primitives for LinuxThreads atomics and stack-frame discovery.

## Important APIs/Data Structures
Declares `testandset`, `__compare_and_swap`, and defines `CURRENT_STACK_FRAME`.

## Control Flow
Architecture assembly handles atomic test-and-set/CAS and stack pointer capture.

## Dependencies
Includes `<features.h>` and depends on NDS32 assembler constraints.

## Integration Points
Used by generic fastlocks and NDS32 public spinlock implementation.

## Risks
If CAS is declared but not linked correctly, generic lock code can fail at link time. Stack-frame lookup must match thread stack direction and descriptor placement.

## Test/Build Signals
NDS32 builds should link atomics and pass mutex, spinlock, and thread creation tests.
