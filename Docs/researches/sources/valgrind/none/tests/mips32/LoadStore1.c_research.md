# Research: sources/valgrind/none/tests/mips32/LoadStore1.c

## Purpose
This file is a variant of `LoadStore.c` that stresses many of the same MIPS32 store and unaligned access instructions at different offsets. It broadens byte-lane and misalignment coverage.

## Important APIs/data structures
It defines the same `mem`, `mem1`, and `mem2` arrays and the same macro/helper structure: `TESTINST1`, `TESTINSTsw`, `ppMem()`, `ppMem1()`, and `ppMem0()`. The difference is in the offset choices inside `main()`, which emphasize odd and boundary-crossing positions.

## Control flow
`main()` runs labeled groups for `sb`, `sh`, `sw`, and, for pre-ISA-revision-6 targets, `swl`, `swr`, `ulw`, `usw`, and paired `swl`/`swr` cases. Each macro invocation emits inline assembly, reads back memory, and prints output. Memory arrays are reset after each printed group.

## Dependencies
The source depends on MIPS32 assembly support and compile-time `__mips_isa_rev` definitions. It uses only standard I/O at the C level.

## Integration points
The integration target is Valgrind's MIPS load/store emulation around misaligned addresses and partial-word instructions. Compared with `LoadStore.c`, this variant improves coverage for offsets such as 1, 3, 5, 7, 31, 35, 41, and 51.

## Risks
Expected output is architecture-specific, especially for endianness and ISA revision. The test also relies on pseudo-instruction assembly for `ulw`/`usw` where supported by the assembler.

## Test/build signals
Build requires a MIPS assembler accepting the listed instructions. Runtime success is the printed instruction/memory trace with no assembler/runtime illegal-instruction errors.
