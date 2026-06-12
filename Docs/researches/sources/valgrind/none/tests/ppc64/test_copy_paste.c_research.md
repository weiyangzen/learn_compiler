# Research: sources/valgrind/none/tests/ppc64/test_copy_paste.c

## Purpose
`test_copy_paste.c` validates PowerISA copy, paste, and copy-paste-abort instruction handling on ISA 3.1-capable systems. It verifies a correct memory-to-memory copy sequence, an out-of-order paste error condition, and that `cpabort` executes without catastrophic failure.

## Important APIs/data structures
The instruction wrappers are `test_copy`, `test_paste`, and `test_cpabort`, each using `.machine push; .machine power9; ...; hwsync; .machine pop` inline assembly. `GET_CR0` reads the condition register and shifts CR0 into the low bits. The test uses two 128-byte, 128-byte-aligned stack buffers because the copy/paste facility requires that size and alignment.

## Control flow
Under `HAS_ISA_3_1`, `main` initializes `src_buffer` with `10 + i` and `dst_buffer` with `i`. It issues `copy` on the source and `paste.` on the destination, reads CR0, and verifies every destination byte equals the source byte. It then resets the destination, calls `paste.` without a preceding copy, and expects `PASTE_ERROR` in CR0. Finally it issues `cpabort` as a smoke test and prints `SUCCESS.` or `FAILURE.`. Without ISA 3.1, it prints a feature-skip line.

## Dependencies
The source depends on ppc64 assembler support for `copy`, `paste.`, and `cpabort`, feature macro `HAS_ISA_3_1`, GNU inline assembly, and C alignment attributes. It includes `<altivec.h>` inside the ISA guard, plus standard string, malloc, integer, and stdio headers.

## Integration points
This test integrates with Valgrind's ppc64 ISA 3.1 test coverage and checks VEX decode plus runtime emulation or pass-through behavior for copy/paste instructions. Its output is intentionally binary: success/failure diagnostics and a skip message when unsupported.

## Risks
These instructions are architecturally constrained by hardware generation, privilege/runtime behavior, and strict buffer alignment. The code uses `PASTE_ERROR == 0`; if architectural condition-code interpretation changes in the test harness, diagnostics may invert. Because debug output is compile-time disabled, enabling it would require expected-output updates.

## Test/build signals
Successful supported runs print `SUCCESS.` and no byte mismatch diagnostics. Unsupported builds print `HAS_ISA_3_1 not detected.` Build failures indicate missing assembler support for the instructions or target macros; runtime failures identify wrong data transfer, wrong paste condition code, or a trap in one of the wrappers.
