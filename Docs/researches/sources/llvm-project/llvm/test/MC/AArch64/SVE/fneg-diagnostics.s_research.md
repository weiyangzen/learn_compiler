# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fneg-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fneg-diagnostics.s`
Purpose: negative coverage for predicated `fneg`. Important symbols: invalid predicate `p8/m` and invalid element-width combinations (`.b`, mixed `.h`/`.s`). Integration role: ensures the assembler rejects unsupported widths and predicate registers before encoding. Risks/study notes: this is a simple validator test, so any widening/narrowing of accepted forms will show up immediately here.
