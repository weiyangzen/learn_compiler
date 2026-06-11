# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ftsmul-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ftsmul-diagnostics.s`
Purpose: negative validation for `ftsmul`. Important checks reject bad widths and forbid MOVPRFX-following use. Integration role: parser/semantic guard for another SVE-only FP helper instruction. Risks/study notes: simpler than `ftmad`; most value is in the MOVPRFX incompatibility contract.
