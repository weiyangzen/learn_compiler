# Research: sources/valgrind/none/tests/s390x/op_exception.c

## Purpose
`op_exception.c` verifies that s390 operation exceptions are suppressing and make forward progress past illegal instructions.

## Important APIs/Data Structures
The file uses volatile global `got_ill`, signal handler `handle_ill`, and `main` with two illegal-instruction sequences.

## Control Flow
`main` installs a SIGILL handler, executes two short invalid instructions, reports if SIGILL occurred without looping, then executes a manually encoded invalid long-form instruction followed by another invalid short instruction to test length-based PSW advancement.

## Dependencies
It uses POSIX `sigaction`, standard I/O/string headers, and s390x `.insn` encodings.

## Integration Points
This catches Valgrind bugs where illegal instruction emulation repeatedly faults at the same address instead of advancing according to decoded length.

## Risks
The test depends on s390-specific suppressing exception semantics. On non-s390 architectures the same pattern would generally loop or behave differently.

## Test/Build Signals
Successful output includes messages indicating illegal instructions do not loop. Build requires signal APIs and s390x assembler support.
