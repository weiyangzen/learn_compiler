# Research: sources/newlib-cygwin/libgloss/mips/hal/syscalls.c

## Purpose
Implements a simple `sbrk` heap allocator for HAL targets using RAM range discovery.

## Important APIs/data structures
Exports `sbrk(int nbytes)`. Uses external `_end`, static `heap_ptr`, `heap_start`, and `heap_size`, plus `_get_ram_range`.

## Control flow
On first call it obtains RAM base and extent. If `_end` lies within RAM, heap starts at `_end`; otherwise it starts at RAM base. Each call checks available space and overflow, returns the previous heap pointer on success, or `(char *)-1` on failure.

## Dependencies
Depends on `_ansi.h`, system headers, and `<mips/hal.h>` for `_get_ram_range`.

## Integration points
Provides newlib heap growth for `malloc` and related allocation routines.

## Risks
The FIXME notes `_get_ram_range` is consulted only during first initialization but heap model is still simplistic. No stack collision check exists after startup, and negative `nbytes` behavior is only guarded by underflow checks.

## Test/build signals
Runtime tests should allocate until exhaustion, test small increments, and verify heap start when `_end` is inside versus outside the reported RAM range.
