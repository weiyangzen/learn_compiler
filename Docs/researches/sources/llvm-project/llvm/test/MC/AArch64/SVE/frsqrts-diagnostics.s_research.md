# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frsqrts-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frsqrts-diagnostics.s`
Purpose: negative validation for reciprocal-square-root step `frsqrts`. Important checks reject `.b`/mismatched widths and MOVPRFX-following use. Integration role: parser and semantic guard for the binary estimate-step instruction. Risks/study notes: paired with the positive file, this documents that only plain vector syntax is accepted.
