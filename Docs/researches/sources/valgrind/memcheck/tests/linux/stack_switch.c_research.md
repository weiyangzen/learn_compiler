# Research: sources/valgrind/memcheck/tests/linux/stack_switch.c

## Purpose
Tests Valgrind stack tracking when a Linux `clone` child runs on an explicitly allocated stack.

## Important APIs/data structures
Uses `mmap`, `clone`, `CLONE_VM`, `CLONE_THREAD`, `VALGRIND_STACK_REGISTER`, and a simple stack-resident buffer in `thread_main`.

## Control flow
The parent maps stack memory, registers the first stack-sized region with Valgrind, starts a clone thread with that stack, sleeps briefly, and exits while the clone function fills and checks a local buffer.

## Dependencies
Requires GNU/Linux `clone` API and feature macros enabling GNU and X/Open declarations. Includes `tests/sys_mman.h` and `valgrind.h`.

## Integration points
Targets Valgrind's awareness of manually supplied thread stacks in thread-like clone configurations.

## Risks
The comment notes ppc64-specific timing and stack-size accommodations. The process exits without explicit deregistration or thread join, which is intentional but makes scheduling timing relevant.

## Test/build signals
A clean Memcheck run should not misclassify the clone stack buffer as invalid stack memory.
