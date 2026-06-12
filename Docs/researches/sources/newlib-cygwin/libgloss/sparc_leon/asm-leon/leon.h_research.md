# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/leon.h

## Purpose
- Defines core SPARC/LEON register bits, interrupt numbers, timer/UART flags, cache ASIs, uncached access prototypes, and interrupt-controller macros.

## Important APIs/Data Structures
- Important APIs include PSR masks, LEON interrupt constants, `LEON_TRAP_TYPE`, UART/timer register flags, ASI constants, `leonbare_leon23_*nocache` prototypes, `LEON_Clear_interrupt`, `LEON_Mask_interrupt`, `sparc_leon_dcache_flush`, `lolevelirqinstall`, and window-overflow hook functions.

## Control Flow
- Inline routines read PSR and flush caches; interrupt macros disable traps around read-modify-write operations to LEON IRQ registers.

## Dependencies
- Depends on `leon3.h`, `amba.h`, SPARC ASIs, and externally initialized IRQ register pointers.

## Integration Points
- This is the main hardware contract consumed by console, timer, IRQ, cache, context-switch, and boot code.

## Risks
- The file mixes LEON2 and LEON3 behavior; version detection and register-pointer initialization must happen before high-level consumers use the macros.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
