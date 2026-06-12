# Research: sources/newlib-cygwin/libgloss/mep/sbrk.c

## Purpose
Implements heap management for MeP.

## Important APIs/Data Structures
Defines `sbrk(int inc)`, `brk(void *ptr)`, helper `is_addr_0`, static `the_break`, and linker symbols `__heap` and `__heap_end`.

## Control Flow
Starts the break at `__heap`. If `__heap_end` is zero, computes a stack-relative limit with a 4096-byte margin. `sbrk` advances within the limit or sets `errno = ENOMEM`; `brk` assigns the break directly.

## Dependencies
Depends on linker heap symbols and `<errno.h>`.

## Integration Points
Feeds malloc and profiling runtimes that allocate buffers.

## Risks
`brk` does not validate the supplied pointer. Stack-relative limit is heuristic when `__heap_end` is zero.

## Test/Build Signals
Malloc should grow until heap limit, then return allocation failure with `ENOMEM`.
