# Research: sources/valgrind/memcheck/tests/noisy_child.c

## Purpose
Tests Memcheck reporting when both parent and child processes produce heap errors after a fork.

## Important APIs/data structures
Uses `malloc`, `free`, `fork`, `assert`, and helper functions `do_child_badness` and `do_parent_badness`.

## Control flow
Allocates and frees a ten-byte block, performs a parent pre-fork write after free, forks, then the child double-frees the pointer while the parent writes past the freed block.

## Dependencies
Depends on POSIX `fork` semantics and heap state duplication across fork.

## Integration points
Exercises Memcheck output handling and error attribution for parent/child processes.

## Risks
Scheduling can interleave parent and child diagnostics. The parent does not wait for the child.

## Test/build signals
Memcheck should report the initial use-after-free, child double free, and parent invalid write without losing process context.
