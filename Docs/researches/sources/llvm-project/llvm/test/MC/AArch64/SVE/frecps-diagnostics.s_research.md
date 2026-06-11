# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frecps-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frecps-diagnostics.s`
Purpose: negative validation for `frecps` reciprocal-step forms. Important checks reject `.b` or mismatched widths and forbid execution after MOVPRFX. Integration role: verifies parser constraints for the non-predicated binary estimate-step instruction. Risks/study notes: MOVPRFX unpredictability is the main nontrivial rule here.
