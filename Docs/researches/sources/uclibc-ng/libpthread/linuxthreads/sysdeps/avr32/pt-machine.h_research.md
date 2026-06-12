# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/avr32/pt-machine.h

## Purpose
Provides AVR32 machine primitives for LinuxThreads synchronization and stack discovery.

## Important APIs/Data Structures
Declares `testandset` and `__compare_and_swap`, defines `CURRENT_STACK_FRAME`, and advertises `HAS_COMPARE_AND_SWAP`.

## Control Flow
The header emits inline/external atomic routines based on `PT_EI`, and reads the stack pointer for current-thread lookup.

## Dependencies
Includes `<features.h>` and depends on AVR32 assembly constraints and ABI.

## Integration Points
Feeds CAS capability into `spinlock.h`, which changes mutex and semaphore fastlock behavior.

## Risks
CAS must provide the acquire semantics expected by LinuxThreads. Stack pointer handling must preserve alignment and descriptor lookup assumptions.

## Test/Build Signals
AVR32 builds should resolve CAS/testandset and pass create/join plus high-contention mutex tests.
