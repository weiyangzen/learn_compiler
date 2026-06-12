# Research: sources/valgrind/gdbserver_tests/watchpoints.c

## Purpose
Fixture for testing GDB watchpoints on reads, writes, read/write access, and heap memory under Valgrind gdbserver.

## Important APIs/Data Structures
Uses static `undefined[10] = "undefined"`, helper `breakme(int line)`, and a heap buffer `k50` allocated with `malloc(50000)`.

## Control Flow
The program hits an initial breakpoint marker, reads indices 0/4/8 with diagnostic output, writes indices 0/4/8 with markers before each write, prints mutated string values, rewrites those indices after watchpoint removal, allocates/fills/frees a large heap buffer with a second breakpoint marker at `free`, and exits.

## Dependencies
Depends on libc allocation, stdio, and string/memory APIs.

## Integration Points
Used by `mcwatchpoints` gdbserver tests with GDB scripts that set read/write watchpoints at selected offsets.

## Risks
Compiler optimization could alter memory access shape, so normal test build flags matter. Watchpoint behavior is debugger- and architecture-sensitive.

## Test/Build Signals
Expected stderr traces reads/writes in order and GDB reports watchpoints at the intended offsets.
