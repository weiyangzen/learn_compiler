# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_unsupported_e32.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_unsupported_e32.s`
This file checks that selected gfx10 instructions cannot be encoded in explicit `_e32` form, using `not llvm-mc` and exact `FileCheck` diagnostics. Important symbols are the rejected suffixes on arithmetic/bit ops like `v_add_co_u32_e32` and `v_mul_lo_u16_e32`; it guards opcode-format tables in the AMDGPU assembler, with the usual risk that table or message refactors require bulk testcase updates.
