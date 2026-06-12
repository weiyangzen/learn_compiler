# Research: sources/newlib-cygwin/libgloss/sparc_leon/bdinit.S

## Purpose
- Provides weak board-initialization hook symbols with no-op defaults.

## Important APIs/Data Structures
- Defines weak aliases `bdinit1`, `bdinit2`, and `prelibchook` backed by local routines that return immediately.

## Control Flow
- Each hook executes `retl; nop`; board-specific objects can override the weak symbols with real initialization.

## Dependencies
- Depends only on SPARC assembler weak/set directives.

## Integration Points
- Called from startup code or board support to allow platform-specific setup before libc/user code.

## Risks
- If an override has the wrong calling convention, early boot can fail before console diagnostics exist.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
