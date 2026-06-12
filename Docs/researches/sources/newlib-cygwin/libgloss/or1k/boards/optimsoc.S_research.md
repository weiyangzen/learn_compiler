# Research: sources/newlib-cygwin/libgloss/or1k/boards/optimsoc.S

## Purpose
Provides OpTiMSoC-specific OR1K board configuration, including early memory-size discovery from network-adapter registers.

## Important APIs/Data Structures
Defines weak board symbols, OpTiMSoC register constants `OPTIMSOC_NA_*`, image-layout magic `OPTIMSOC_GZLL_STRING`, and hooks `_or1k_board_exit`, `_or1k_board_init_early`, and `_or1k_board_init`.

## Control Flow
The exit hook emits a simulator exit nop and loops. Early init requires `__OR1K_MULTICORE__`; without it, it executes a nop and spins. In multicore builds it reads local memory size, stores `_or1k_board_mem_size`, detects a gzll single-image layout, and may move `_or1k_heap_start` past loaded application images.

## Dependencies
Depends on `or1k-asm.h`, `or1k-nop.h`, OpTiMSoC memory-mapped NA registers, and external `_or1k_heap_start`.

## Integration Points
Integrated as `libboard-optimsoc.a`; its computed memory/heap values feed `crt0.S` stack layout and OR1K `_sbrk_r` heap allocation.

## Risks
Boot behavior is tightly coupled to OpTiMSoC register layout and multicore configuration. Misdetecting image layout can overlap heap with application images.

## Test/Build Signals
Build both multicore and non-multicore variants. Runtime checks should validate memory size discovery, heap start adjustment for gzll images, and exit behavior.
