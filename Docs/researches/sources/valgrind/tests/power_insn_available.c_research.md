# Research: sources/valgrind/tests/power_insn_available.c

## Purpose
This probe dynamically tests whether selected POWER instructions are executable on the current host.

## Important APIs/Data Structures
Important pieces are enum `exit_code`, `unsup_insn_env`, `unsup_insn_handler`, `unsup_insn_action`, and `dcbzl_available()`. Currently the only recognized instruction is `dcbzl` on POWER builds.

## Control Flow
On POWER, `main` validates an instruction name, calls the matching test, and returns available/unavailable/unrecognized. `dcbzl_available` allocates aligned memory, installs a `SIGILL` handler, executes the instruction with inline assembly, and catches illegal-instruction traps via `setjmp`/`longjmp`. Non-POWER builds return 255.

## Dependencies
Depends on POSIX signal APIs, `posix_memalign`, inline POWER assembly, and Valgrind architecture macros `VGA_ppc32`, `VGA_ppc64be`, and `VGA_ppc64le`.

## Integration Points
Used by POWER regression tests that need runtime instruction availability rather than only compile-time ISA assumptions.

## Risks
Signal handler state is process-global and not restored. The test can be affected by OS signal restrictions or inline-assembly compiler behavior. Only one instruction is recognized.

## Test/Build Signals
Exit code is the signal: 0 available, 1 unavailable, 2 unrecognized, usage error last in enum on POWER, and 255 on non-POWER.
