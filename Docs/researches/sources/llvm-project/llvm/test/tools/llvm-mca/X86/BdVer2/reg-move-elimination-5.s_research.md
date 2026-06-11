# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/reg-move-elimination-5.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/reg-move-elimination-5.s`
Purpose: same integer rename-chain idea as the previous file, but widened to 64-bit `xorq/movq`. Important symbols are the identical mapping totals and timeline shape, demonstrating that the backend treats 32-bit and 64-bit register-copy chains similarly for these checks. Integration role is width-consistency coverage for GPR moves; risk is width-specific renaming changes.
