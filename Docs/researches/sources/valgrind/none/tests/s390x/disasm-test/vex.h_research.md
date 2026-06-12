# Research: sources/valgrind/none/tests/s390x/disasm-test/vex.h

## Purpose
`vex.h` declares the small VEX wrapper interface used by the disasm-test verifier.

## Important APIs/Data Structures
It exposes `void vex_init(void)` and `const char *vex_disasm(const unsigned char *codebuf, int *spec_exc)`. There are no public data structures in this header.

## Control Flow
The header has only include guards and declarations. Callers are expected to initialize once with `vex_init`, then repeatedly call `vex_disasm` with instruction bytes and an output flag for specification exceptions.

## Dependencies
It has no include dependencies beyond the C compiler. The implementation dependency is `vex.c`, which provides the LibVEX-backed behavior.

## Integration Points
`verify.c` includes this header to decouple verification logic from LibVEX internals.

## Risks
The returned string lifetime is implementation-owned and overwritten on later calls, so callers must copy it before the next disassembly if they need persistence.

## Test/Build Signals
Successful build signal is that the verifier can include this header without pulling VEX internals. Runtime behavior is validated through `verify.c` and `vex.c`.
