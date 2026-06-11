# Research: sources/llvm-project/llvm/test/tools/llvm-ml/jmp_short.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/jmp_short.asm`
Purpose: tests case-insensitive parsing of `short` branch qualifier and its erasure in output. Important symbols/configuration: several capitalization variants of `jmp short t1_label`. Dependencies/integration: parser normalization only. Risks/study notes: not checking encoding size, only textual lowering.
