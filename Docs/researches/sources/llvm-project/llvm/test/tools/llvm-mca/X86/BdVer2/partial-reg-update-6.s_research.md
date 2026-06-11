# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/partial-reg-update-6.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/partial-reg-update-6.s`
Purpose: tests memory-form `lzcntw` with false dependencies on `%ecx/%cx` and explicit comments that folded loads can still start immediately. The sequence `imul %edx,%ecx; lzcnt (%rsp),%cx; lzcnt 2(%rsp),%cx` checks both partial-register hazards and load behavior, with 7500 total uOps and strong EX/load/mul pressure. Integration role is multi-mechanism hazard coverage; risk is debugging ambiguity because failures could come from either load-start or partial-reg rules.
