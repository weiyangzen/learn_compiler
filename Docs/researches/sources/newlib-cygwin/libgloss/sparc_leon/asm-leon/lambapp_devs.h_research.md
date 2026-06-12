# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/lambapp_devs.h

## Purpose
- Centralizes AMBA vendor and device numeric IDs used to match LEON SoC peripherals.

## Important APIs/Data Structures
- Provides `VENDOR_*` constants and device IDs such as `GAISLER_LEON3`, `GAISLER_APBUART`, `GAISLER_IRQMP`, `GAISLER_GPTIMER`, plus ESA, OpenChip, Gleichmann, Sun, Orbita, and other vendor ranges.

## Control Flow
- There is no control flow; discovery code compares PnP vendor/device fields against these constants.

## Dependencies
- Depends only on the AMBA vendor/device registry values encoded in hardware configuration space.

## Integration Points
- Used with `lambapp.h` macros and scan routines to bind console, timer, interrupt controller, memory, and optional peripherals.

## Risks
- Incorrect IDs lead to missing or wrong device binding during early boot, where diagnostics may not yet be available.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
