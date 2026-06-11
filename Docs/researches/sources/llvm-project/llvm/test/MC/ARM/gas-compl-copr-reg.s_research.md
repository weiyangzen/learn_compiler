# Research: sources/llvm-project/llvm/test/MC/ARM/gas-compl-copr-reg.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/gas-compl-copr-reg.s`
Purpose: GNU-compatibility test that `crN` parses as coprocessor register `cN` in `ldc`/`stc`. Important symbols are `p12/cr4` and `p14/cr6` with exact encodings repeated twice. Integration role is syntax compatibility with GAS front-end expectations; low risk, but valuable for parser alias stability.
