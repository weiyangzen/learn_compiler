# Research: sources/llvm-project/llvm/test/tools/llvm-ml/reserved_words_conflict.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/reserved_words_conflict.asm`
Purpose: tests that reserved words can still be used as identifiers in nonconflicting contexts. Important symbols/configuration: instruction `call dword ptr [eax]` and data label `t2 dword 5`. Dependencies/integration: parser must distinguish keyword-as-type from label names based on context. Risks/study notes: useful ambiguity-resolution regression test.
