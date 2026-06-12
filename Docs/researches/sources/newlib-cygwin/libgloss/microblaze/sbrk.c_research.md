# Research: sources/newlib-cygwin/libgloss/microblaze/sbrk.c

## Purpose
Implements MicroBlaze heap growth for newlib allocation.

## Important APIs/Data Structures
Uses linker symbols `_heap_start`, `_heap`, `_heap_end`, and static `heap_ptr`; defines `_sbrk`/`sbrk` style heap extension.

## Control Flow
Initializes `heap_ptr`, advances it by requested size while respecting the configured heap end, and returns the previous pointer or failure.

## Dependencies
Depends on linker script heap symbols and errno/newlib conventions.

## Integration Points
Feeds `malloc` for standalone MicroBlaze programs.

## Risks
Heap bounds depend entirely on linker script correctness. Stack collision is only prevented if `_heap_end` is accurate.

## Test/Build Signals
Allocation should start at the configured heap and fail when exceeding `_heap_end`.
