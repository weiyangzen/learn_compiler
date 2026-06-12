# Research: sources/valgrind/memcheck/tests/amd64-linux/int3-amd64.c

## Purpose
amd64 Linux test for SIGTRAP context after an `int $3` instruction, verifying that the saved RIP points to the next instruction.

## Important APIs/Data Structures
`rip_at_sig` stores the handler-observed PC. `int_handler` reads `ucontext_t.uc_mcontext.gregs[REG_RIP]`; `register_handler` installs a `SA_SIGINFO` handler.

## Control Flow
Main registers the SIGTRAP handler, uses inline assembly to record the address of label `zz_int`, executes `int $3`, and checks that `rip_at_sig == intaddr + 1` before printing PASS or FAIL.

## Dependencies
Depends on GNU ucontext register names, amd64 instruction length for `int3`, signal delivery, and non-PIE linker behavior to avoid warnings.

## Integration Points
Built as `int3-amd64` in the amd64-linux Makefile and compared against `int3-amd64.stdout.exp`.

## Risks
ucontext layout and trap PC semantics are platform-specific. Inline assembly label address handling can be sensitive to compiler/linker modes.

## Test/Build Signals
Passing signal is stdout containing `main`, handler text, and `PASS`.
