# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frecpe-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frecpe-diagnostics.s`
Purpose: negative tests for reciprocal-estimate `frecpe`. Important checks reject `.b` width and mark MOVPRFX-following use as unpredictable, suggesting plain `mov`. Integration role: captures both operand validation and special prefix incompatibility diagnostics for a non-predicated FP estimate instruction. Risks/study notes: MOVPRFX restrictions here differ from many predicated arithmetic ops that allow the prefix.
