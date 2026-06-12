# Research: sources/newlib-cygwin/libgloss/sparc_leon/fpu.S

## Purpose
- Handles floating-point disabled traps and preserves per-thread FPU state.

## Important APIs/Data Structures
- Defines `_fpdis_enable`, `_fpdis_enable_svt`, `fpustate_default`, `fpustate_owner`, and `fpustate_current`.

## Control Flow
- On FPU disabled traps, it stores previous FPU registers when needed, loads/restores the current FPU context, enables EF in PSR, and returns from trap.

## Dependencies
- Depends on SPARC FPU registers, trap return rules, and the FPU frame layout from `leonstack.h`/window macros.

## Integration Points
- Integrates with context switching by letting `contextswitch.c` track `fpustate_current` in saved thread contexts.

## Risks
- Incorrect FPU ownership tracking leaks floating-point state across threads or returns with EF disabled unexpectedly.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
