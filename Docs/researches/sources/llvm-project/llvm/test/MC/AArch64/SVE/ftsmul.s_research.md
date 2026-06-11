# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ftsmul.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ftsmul.s`
Purpose: positive encode/decode tests for `ftsmul` on `.h/.s/.d`. Important configuration marks the instruction as `sve`-only by expecting errors for both no-feature and `+sme`. Integration role: ensures streaming SME does not accidentally accept an SVE-only instruction. Risks/study notes: the SVE-vs-SME distinction is the main study point.
