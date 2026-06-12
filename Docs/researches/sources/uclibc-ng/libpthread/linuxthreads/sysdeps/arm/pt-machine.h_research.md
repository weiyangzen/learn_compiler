# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/arm/pt-machine.h

## Purpose
Defines ARM-specific stack and test-and-set primitives for LinuxThreads.

## Important APIs/Data Structures
Defines `testandset` variants and `CURRENT_STACK_FRAME`. The implementation has conditional paths for architecture/compiler support.

## Control Flow
`testandset` uses ARM-specific atomic mechanisms or fallbacks selected by preprocessor conditions. `CURRENT_STACK_FRAME` reads the current stack pointer into a C-visible value.

## Dependencies
Includes `<features.h>` and depends on ARM architecture feature macros exposed by the compiler/toolchain.

## Integration Points
`spinlock.c` uses `testandset` for raw spin acquisition and CAS fallback paths. `pthread.c` uses stack-frame lookup when deriving `thread_self`.

## Risks
ARM atomic instruction availability varies by CPU generation. A wrong conditional can produce non-atomic locks or missing symbols.

## Test/Build Signals
Build for supported ARM variants, then run mutex/spinlock stress tests and thread-self detection with default and user-provided stacks.
