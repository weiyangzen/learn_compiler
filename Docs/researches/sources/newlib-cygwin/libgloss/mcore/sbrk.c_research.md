# Research: sources/newlib-cygwin/libgloss/mcore/sbrk.c

## Purpose
Heap growth implementation for MCore.

## Important APIs/Data Structures
`_sbrk(size_t incr)`, static `heap_end`, `_end`.

## Control Flow
Initializes the heap at `_end`, checks against the current stack address, prints and exits on collision, otherwise advances the break.

## Dependencies
`<sys/types.h>`, `<sys/stat.h>`, `<stdlib.h>`, `glue.h`, `_write`, linker `_end`.

## Integration Points
Backs malloc/newlib allocation in the CMB library.

## Risks
Collision check only tests the previous heap against stack before increment, so large increments can cross the stack.

## Test/Build Signals
Runtime signal is monotonically increasing heap pointers or a collision message.
