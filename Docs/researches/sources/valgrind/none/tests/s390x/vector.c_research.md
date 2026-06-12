# Research: sources/valgrind/none/tests/s390x/vector.c

## Purpose
Covers a broad set of base s390x vector facility instructions: loads/stores, replicate, element load/store, mask generation, pack/unpack, merge, permute, select, sign/zero extension, partial load/store, memory-pool operations, and upper vector registers.

## Important APIs/Data Structures
Uses `s390_test_generate()` from `vector.h` to define one generated test per instruction or instruction group. Notable cases use `random_memory_pool`, scalar register operands, CC capture for saturating packs, and an explicit `test_upper16_registers` sequence for v21..v24.

## Control Flow
`main()` initializes the memory pool, runs foundational load/store tests first, then executes groups with `test()` or `test_once()`. Tests that depend on memory contents call `randomize_memory_pool()` between iterations.

## Dependencies
Depends entirely on `vector.h` for operand generation, printing, and random data. The inline assembly requires s390x vector facility mnemonics and register support.

## Integration Points
Acts as the general vector smoke/regression suite for Valgrind's s390x vector instruction decoding and execution model.

## Risks
Adding or reordering tests changes deterministic random streams and expected output. Several generated snippets intentionally combine multiple instructions, so a failure may be in setup or in the target instruction. Upper-register coverage is sensitive to save/restore correctness.

## Test/Build Signals
Passing output is a deterministic sequence of `insn` blocks. Build failures usually mean missing vector facility assembler support; runtime diffs point to vector register, memory, or CC semantics.
