# Research: sources/newlib-cygwin/libgloss/pru/sbrk.c

## Purpose
Implements PRU heap extension for malloc-family allocation.

## Important APIs/Data Structures
Uses linker symbol `_heap_start`, static `heap_end`, current stack address probing, and low-level `_write`/`exit` for out-of-memory reporting.

## Control Flow
Initializes `heap_end` on first call, records the previous heap end, advances by the requested size, checks against the current stack, and returns the old break or exits on collision.

## Dependencies
Depends on linker-defined heap start, stack growing behavior, and PRU memory layout.

## Integration Points
Included in PRU `libgloss.a` as the allocator backend for newlib.

## Risks
The stack-collision check is approximate and memory-model dependent; failure exits the program rather than returning a recoverable error.

## Test/Build Signals
Malloc/free smoke tests and deliberate heap exhaustion tests on PRU are useful runtime signals.
