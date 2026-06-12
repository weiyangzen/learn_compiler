# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/leoncompat.h

## Purpose
- Provides a small compatibility layer for checking the currently detected LEON CPU version.

## Important APIs/Data Structures
- Defines `LEONCOMPAT_VERSION`, `LEONCOMPAT_VERSION_ISLEON3`, and declares `_leon_version`.

## Control Flow
- No flow is present; consumers branch on `_leon_version`, typically defaulting to LEON3 behavior.

## Dependencies
- Depends on `leon.h` and on startup code initializing `_leon_version` in assembly data.

## Integration Points
- Used by timer, console, and low-level hardware selection paths that differ between LEON2 and LEON3.

## Risks
- If `_leon_version` is not initialized before use, code can choose the wrong register map or interrupt model.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
