# Research: sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/KnownBitsTest.cpp

Source group: `group-007232-0bcfedf41c11`
Grouped report: `Docs/researches/groups/group-007232-0bcfedf41c11_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/KnownBitsTest.cpp`
- Purpose: exhaustive behavioral coverage for `GISelValueTracking` known-bits, known-zeroes, sign-bit, sign-bit count, alignment, metadata, power-of-two, and min/max reasoning on scalar values.
- Key symbols: almost every test builds small MIR fragments and then queries `GISelValueTracking` on a copied result register; covered ops include PHIs, casts, logic, shifts, add/sub/mul, compares, selects, merges/unmerges, byte/bit reverse, range metadata, `ASSERT_*`, `SEXT_INREG`, `UBFX/SBFX`, `CTPOP`, `UADDO`, and target-specific AMDGPU intrinsics/load opcodes.
- Dependencies/integration/risks/study notes: this file is effectively a specification for conservative bit reasoning. Many expectations are intentionally not maximal precision, and comments explain why analysis stops on loops, non-generic regs, invalid shifts, unknown metadata widths, or common-bit-only vector/scalar reasoning.
