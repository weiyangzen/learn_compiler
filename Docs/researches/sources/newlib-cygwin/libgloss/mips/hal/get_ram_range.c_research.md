# Research: sources/newlib-cygwin/libgloss/mips/hal/get_ram_range.c

## Purpose
Converts legacy `get_mem_info` size reporting into a RAM base and extent pair for HAL startup and heap allocation.

## Important APIs/data structures
Exports `_get_ram_range(void **ram_base, void **ram_extent)`. Uses local `struct s_mem` with 32-bit `size`, external `get_mem_info`, and `K0BASE` adjusted for ABI64 or 32-bit ABIs.

## Control flow
The function verifies `unsigned int` is four bytes, calls `get_mem_info`, optionally stores KSEG0 base as RAM base, and stores KSEG0 base plus reported memory size as RAM extent.

## Dependencies
Depends on `_ansi.h`, system type/stat headers, and a board or monitor implementation of `get_mem_info`.

## Integration points
Used by `hal/crt0.S` to choose an initial stack and by `hal/syscalls.c` to initialize heap bounds.

## Risks
The function assumes `get_mem_info` returns a memory size, not a top address. It models RAM as one contiguous KSEG0 range, which is insufficient for sparse memory maps.

## Test/build signals
Runtime validation should compare returned extent to monitor-reported memory on 32-bit and ABI64 builds and verify behavior when `unsigned int` is not four bytes.
