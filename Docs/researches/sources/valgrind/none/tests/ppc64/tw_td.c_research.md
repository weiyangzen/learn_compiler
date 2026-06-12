# Research: sources/valgrind/none/tests/ppc64/tw_td.c

## Purpose
Tests PowerPC trap-word (`tw`) and, on PPC64, trap-doubleword (`td`) instructions for all 32 TO condition-code values. It records whether each instruction traps for representative less-than, equal, and greater-than operand pairs.

## Important APIs/Data Structures
- `try` installs a temporary `SIGTRAP` handler, executes a candidate trap function, catches traps with `setjmp`/`longjmp`, restores default handling, and prints `TRAP` or `no trap`.
- `tw_0` through `tw_31` are inline-assembly wrappers for `tw <TO>, rA, rB`.
- Under `__powerpc64__`, `td_0` through `td_31` wrap `td <TO>, rA, rB`.
- `TW_GROUP` and `TD_GROUP` macros invoke each wrapper with `(-150,-100)`, `(-100,-100)`, and `(-50,-100)`.

## Control Flow
`main` expands `TW_GROUP` for TO values 0 through 31. On PPC64 it also expands `TD_GROUP` for the same TO range. Each expansion calls `try` three times. `try` sets up `SIGTRAP`, calls the wrapper, marks `trapped` if the signal handler long-jumps back, resets `SIGTRAP` to default, and prints a deterministic line with the operands and outcome.

## Dependencies
- Uses `<signal.h>`, `<setjmp.h>`, `<string.h>`, and `<assert.h>` for signal recovery.
- Requires assembler support for `tw`; `td` is compiled only for `__powerpc64__`.
- Depends on PPC trap instructions raising `SIGTRAP` in the host/Valgrind environment.

## Integration Points
- Standalone Valgrind PPC64 regression with sibling `.vgtest`, `.stdout.exp`, and `.stderr.exp`.
- Exercises exception delivery and recovery, complementing instruction-result tests that only inspect registers or memory.
- The printed matrix provides a compact semantic oracle for TO bit decoding.

## Risks
- Signal handling is process-global; failures to restore `SIGTRAP` would affect later cases, though the function resets it after each attempt.
- The source contains apparent duplicated/extra braces or duplicated function declarations in the visible file; if that is not tolerated by the compiler used in this repository, build failure is the signal.
- Trap behavior depends on signed comparison semantics and correct TO bit interpretation.

## Test/Build Signals
- Successful runs print lines like `tw_0(-150,-100) -> no trap` or `... -> TRAP`, followed by `td_*` lines on PPC64.
- Expected-output comparison is the primary regression signal.
- Any unexpected signal type, missing trap, or build failure indicates a Valgrind, assembler, or source-structure issue.
