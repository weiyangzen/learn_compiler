# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ftssel-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ftssel-diagnostics.s`
Purpose: negative parser checks for `ftssel`. Important checks reject `.b` and MOVPRFX-following use as unpredictable. Integration role: documents constraints for this SVE-only FP select-like instruction. Risks/study notes: diagnostic coverage is intentionally light because the syntax surface is small.
