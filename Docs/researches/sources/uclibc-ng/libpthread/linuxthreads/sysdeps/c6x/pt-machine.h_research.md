# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/c6x/pt-machine.h

## Purpose
Provides C6x-specific stack and atomic hooks for LinuxThreads.

## Important APIs/Data Structures
Declares `__compare_and_swap`, defines `testandset`, `WRITE_MEMORY_BARRIER`, `READ_MEMORY_BARRIER`, `CURRENT_STACK_FRAME`, and `THREAD_STACK_OFFSET`.

## Control Flow
`testandset` is implemented in terms of compare-and-swap. Stack pointer access goes through `get_stack_pointer()`. Barriers are defined as empty macros for this target.

## Dependencies
Includes `<features.h>` and depends on the architecture CAS implementation being available elsewhere.

## Integration Points
`manager.c` uses `THREAD_STACK_OFFSET` when computing clone stack top. `spinlock.h` uses the atomic declarations for fastlocks.

## Risks
Empty barriers assume the architecture/toolchain memory model makes them unnecessary. A wrong stack offset causes malformed clone stacks.

## Test/Build Signals
C6x builds should validate thread creation stack positioning and lock stress behavior under optimization.
