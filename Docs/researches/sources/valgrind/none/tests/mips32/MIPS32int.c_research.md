# Research: sources/valgrind/none/tests/mips32/MIPS32int.c

## Purpose
This large MIPS32 integer instruction test exercises arithmetic, logical, bitfield, load, shift, multiply/divide, move, and HI/LO register operations through inline assembly. It is a broad instruction semantics regression suite for Valgrind's MIPS32 backend.

## Important APIs/data structures
Macros `TESTINST1`, `TESTINST2`, `TESTINST3`, `TESTINST3a`, `TESTINST4`, `TESTINSN5LOAD`, and `TESTINSN_HILO` encode different instruction forms and print result registers. The constant `mem[]` supplies load-test bytes/words. The macros explicitly move operands into MIPS registers, run one instruction, then move results back to C variables for printing.

## Control flow
`main()` is organized as a sequence of labeled instruction groups. It starts with add/add-immediate and logical operations, covers count-leading, divide, extract/insert bitfields under ISA gates, load families, `lui`, left/right loads, multiply-accumulate and move-if-zero/nonzero for older ISA revisions, then continues through many OR/NOR/shift/set-less-than/subtract/xor cases and final HI/LO transfer checks.

## Dependencies
The file depends on MIPS32 GCC-style inline assembly, MIPS register names, and compile-time macros such as `__mips` and `__mips_isa_rev`. Some instructions are guarded out for ISA revision 6 or require MIPS32 revision 2 or later.

## Integration points
This is a central integration test for Valgrind's MIPS32 integer decoder and execution semantics. It verifies general-purpose register results, immediate handling, signed versus unsigned behavior, bitfield operations, memory loads, and HI/LO side effects.

## Risks
The file is highly target-specific and will not compile on non-MIPS compilers. The expected trace is long and sensitive to ISA revision, assembler interpretation, and endianness. Some grouped labels, such as the `SUB` section using `subu` strings, should be interpreted from the actual instruction text in each macro call.

## Test/build signals
Build success requires a MIPS32 toolchain and matching ISA support for the guarded instructions. Runtime success is a deterministic stdout trace for every instruction group without illegal instructions, signal traps, or mismatched expected-output comparisons in the harness.
