# Research: sources/valgrind/memcheck/tests/amd64/insn-pmovmskb.c

## Purpose
This regression test checks Memcheck definedness propagation for `pmovmskb`, which extracts the high bits of 16 vector bytes into an integer mask.

## Important APIs/Data Structures
`V128` stores two 64-bit lanes. Helpers `getMSBs16x8`, `set_vbits`, `print`, `use`, and `doit` manipulate vector data and validity bits.

## Control Flow
Each `doit` case marks a vector partially undefined, runs `pmovmskb`, computes the expected undefined mask from the vbits vector, and then either prints defined result bits or uses undefined bits in branches to force Memcheck diagnostics.

## Dependencies
It depends on `../../memcheck.h`, SSE2 inline assembly, and `stdio`.

## Integration Points
Built by the amd64 Makefile with expected stdout/stderr variants. It validates Memcheck's shadow transfer for bit extraction from vector lanes.

## Risks
The mapping from vector byte MSBs to output mask bits is endian-sensitive and explicitly little-endian. Compiler behavior must not optimize away the conditional uses.

## Test/Build Signals
Expected stdout lists defined bit results; expected stderr contains one diagnostic per intentionally undefined output bit.
