# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ftmad-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ftmad-diagnostics.s`
Purpose: negative coverage for `ftmad`, a tied three-vector-plus-immediate instruction. Important checks: invalid widths, destination/source tie requirement, immediate range `[0,7]`, and predicated MOVPRFX incompatibility warning that suggests unpredicated `movprfx`. Integration role: validates a more specialized FP instruction with unusual immediate and prefix rules. Risks/study notes: this file is one of the few to distinguish predicated vs unpredicated MOVPRFX in the diagnostic text.
