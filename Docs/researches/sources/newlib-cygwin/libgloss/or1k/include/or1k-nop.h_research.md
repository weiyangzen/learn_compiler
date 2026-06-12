# Research: sources/newlib-cygwin/libgloss/or1k/include/or1k-nop.h

## Purpose
Defines simulator-recognized OR1K `l.nop` immediate codes.

## Important APIs/Data Structures
Provides `OR1K_NOP_K_NOP`, `OR1K_NOP_K_EXIT`, `OR1K_NOP_K_PUTC`, and `OR1K_NOP_K_EXIT_QUIET`.

## Control Flow
Header-only constants; runtime behavior occurs when board/outbyte assembly emits `l.nop` with these immediates.

## Dependencies
No external dependencies beyond preprocessing include guards.

## Integration Points
Used by board exit hooks and fallback byte output paths to communicate with simulators.

## Risks
Consumers must use the exact constant names. The board template references a non-existent `OR1K_NOP_EXIT_SILENT`, which would not assemble without correction.

## Test/Build Signals
Assembly build of every board file is the main signal; simulator smoke tests should confirm exit and putc nop effects.
