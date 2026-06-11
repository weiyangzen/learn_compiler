# Research: sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-complex-att.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-complex-att.s`
Purpose: AT&T-syntax encoding test for complex AMX FP16 ops `tcmmimfp16ps` and `tcmmrlfp16ps`. Important coverage is two register triplets for each instruction with fixed bytes. Risk: tiny but valuable because these instructions are rare and easy to regress in tables. Study note: complements the error test that enforces distinct `tmm` operands.
