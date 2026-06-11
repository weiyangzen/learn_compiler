# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/reg-move-elimination-4.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/reg-move-elimination-4.s`
Purpose: integer rename-chain test for 32-bit GPR moves after `xorl %eax,%eax`. The key checks are 12 integer PRF mappings, no FPU mappings, and a clean serialized move chain through `%ebx/%ecx/%edx/%eax`. Integration role is GPR-side counterpart to vector move-elimination tests; risk is that the report still models moves as executable 1-uop ops rather than fully disappearing.
