# Research: sources/newlib-cygwin/libgloss/sparc/sparclite.h

## Purpose
This header provides SPARClite C inline assembly helpers and initialization constants for cache, ASI, PSR, ASR, and register-window support.

## Important APIs/Data Structures
It defines `read_asi`, `write_asi`, `write_asi_volatile`, `read_psr`, `write_psr`, `read_asr`, `write_asr`, assembler symbol `__WINSIZE`, and constants `PSR_INIT`, `TBR_INIT`, `WIM_INIT`, and `STACK_SIZE`.

## Control Flow
There is no runtime control flow in the header. Macro expansion emits SPARC load/store alternate-space, PSR moves, ASR reads/writes, and compile-time `__WINSIZE` assignment based on `SL933`.

## Dependencies
It depends on GCC statement expressions and SPARC inline assembly constraints. ASI operands must be compile-time constants.

## Integration Points
`cache.c` and `salib.c` use this header for hardware register access and window sizing.

## Risks
Inline assembly constraints and constant ASI requirements make portability fragile. Wrong `SL933` selection changes register-window trap behavior.

## Test/Build Signals
Build signals are successful compilation with GCC for SPARC. Runtime tests should validate ASI/ASR reads and cache-control callers on the selected SPARClite CPU.
