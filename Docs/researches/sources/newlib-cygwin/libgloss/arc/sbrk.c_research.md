# Research: sources/newlib-cygwin/libgloss/arc/sbrk.c

## Purpose

`sbrk.c` implements ARC heap growth for newlib allocation.

## Important APIs and Data Structures

The exported API is `_sbrk(size_t nbytes)`. It uses linker symbols `START_HEAP` and `END_HEAP` from `arc-symbols.h` and maintains a static `heap_ptr`.

## Control Flow

On first call, `heap_ptr` starts at `START_HEAP`. Each call aligns it to 8 bytes, remembers the previous pointer, checks whether the requested increment stays below `END_HEAP`, advances on success, or returns `(caddr_t)-1` with `ENOMEM`.

## Dependencies

It depends on sys/types, sys/errno, `arc-symbols.h`, and linker scripts defining heap bounds.

## Integration Points

This file supports malloc and other dynamic allocation in nSIM, hostlink, UART, and ARC64 libraries that reuse ARC support.

## Risks

There is no stack collision check beyond the fixed `END_HEAP`. Negative or huge size_t-equivalent requests are not specially handled.

## Test and Build Signals

Build signals are resolved heap symbols. Runtime signals include aligned allocations, malloc success within heap bounds, and `ENOMEM` at exhaustion.
