# Research: sources/llvm-project/llvm/test/MC/ARM/mul-v4.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mul-v4.s`
Purpose: regression that classic multiply and long-multiply instructions are accepted already in ARMv4. Important symbols are `mul`, `mla`, `smlal`, `umlal` with flag-setting and conditional forms. Integration role is minimum-architecture gating for multiply families; study note: the file exists because this was previously under-enabled.
