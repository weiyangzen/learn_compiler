# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmulx.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmulx.s`
Purpose: positive encode/decode coverage for predicated `fmulx` on `.h/.s/.d`. Important configuration mirrors the standard SVE test harness and adds MOVPRFX compatibility cases. Integration role: verifies opcode bytes, instruction printing, feature gating, and unknown-disassembly behavior. Risks/study notes: narrower than `fmul.s`, focused on the tied predicated vector form only, so it complements the diagnostics file cleanly.
