# Research: sources/valgrind/none/tests/x86-linux/hang.c

## Purpose
A minimal faulting program used to ensure Valgrind reports a bad memory write rather than hanging.

## Important APIs/Data Structures
The only operation is a volatile write to address `0xDEADBEEF`.

## Control Flow
`main` writes one byte to the invalid address and would return 0 only if the write somehow succeeded.

## Dependencies
Depends on 32-bit Linux fault delivery and Valgrind invalid-address handling.

## Integration Points
Integrates with a `.vgtest`/stderr expected output for hang regression coverage.

## Risks
The test intentionally crashes. Address validity assumptions are conventional but not formally portable.

## Test/Build Signals
Expected signal is a segmentation-fault style diagnostic and harness-controlled termination, not a timeout.
