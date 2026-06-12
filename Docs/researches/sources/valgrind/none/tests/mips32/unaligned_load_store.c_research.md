# Research: sources/valgrind/none/tests/mips32/unaligned_load_store.c

## Purpose
This file tests MIPS32 legacy unaligned word load instructions `lwl` and `lwr` under Valgrind. It verifies how partial unaligned loads merge bytes into an existing register value and then stores the merged words back into a global memory buffer for stdout comparison.

## Important APIs/Data Structures
- `mem[]` is an eight-word global buffer initialized with fixed hex patterns used both as source data and output storage.
- `printMem(char *s)` prints a phase label and `mem[0]` through `mem[6]`.
- Inline assembly blocks use `move`, `lw`, `lwl`, `lwr`, and `sw` with offsets 4 through 7 from the same base pointer.
- The instruction body is compiled only when `__mips_isa_rev < 6`, because MIPS revision 6 removed these legacy unaligned load forms.

## Control Flow
For pre-r6 targets, `main` prints the initial buffer before `lwl`, performs four `lwl` cases with offsets 4, 5, 6, and 7 using `mem[0]` as the initial register content, stores the merged results into `mem[2]` through `mem[5]`, and prints the buffer again. It then resets all eight words to their original constants, repeats the same pattern with `lwr`, and prints the post-`lwr` state. On r6 targets the guarded body is skipped and the program returns zero.

## Dependencies
The file depends on `<stdio.h>`, MIPS inline assembly, and compiler-provided `__mips_isa_rev`. It is designed for Valgrind's MIPS32 none tests and consumes the corresponding endian-specific expected stdout fixtures for unaligned load/store behavior.

## Integration Points
The meaningful integration surface is stdout from `printMem`. The `.vgtest`/expected-output layer selects the right expected file for little- or big-endian MIPS because `lwl`/`lwr` byte-lane effects are endian-sensitive. This source also checks that Valgrind models register merge semantics rather than treating the load as a plain aligned word access.

## Risks
Running this on MIPS r6 would be invalid without the preprocessor guard. Endianness is central to the expected values, so a mismatched expected fixture gives false failures. The function prints only seven of eight `mem` entries, making `mem[7]` a reset/source stabilizer rather than part of the visible oracle.

## Test/Build Signals
Passing output contains `PRE lwl`, `POST lwl`, `PRE lwr`, and `POST lwr` sections with exact hex words. On r6 targets, no stdout is expected. Failures usually show byte-order mismatches, incorrect merge behavior at offsets 5 to 7, or assembler rejection of removed instructions.
