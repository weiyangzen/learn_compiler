# Research: sources/newlib-cygwin/libgloss/sparc_leon/lcpuinit.S

## Purpose
- Performs early CPU/peripheral discovery for LEON3 and seeds key runtime globals.

## Important APIs/Data Structures
- Defines weak `cpuinit` via `_cpuinit`, exports `irqmp`, and references `console`, `rtc`, and `jiffies_64`.

## Control Flow
- It reads PSR version, scans AMBA for APB bridge, APBUART, GPTIMER, and IRQMP, computes register bases, and stores them into global pointers.

## Dependencies
- Depends on `busscan.S` helpers, hard-coded AMBA vendor/device IDs, and LEON3 configuration-space layout.

## Integration Points
- Runs before C runtime components depend on console, timer, or interrupt-controller addresses.

## Risks
- If AMBA scanning fails, defaults may remain in place and later console/timer/IRQ setup can silently target the wrong address.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
