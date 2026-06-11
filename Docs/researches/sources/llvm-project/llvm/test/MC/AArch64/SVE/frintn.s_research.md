# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frintn.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frintn.s`
Purpose: positive tests for predicated `frintn` on `.h/.s/.d`, plus MOVPRFX compatibility. Important symbols: feature gating via `sve or sme` and exact encoding bytes. Integration role: locks down round-to-nearest behavior in the MC layer. Risks/study notes: because syntax is uniform, this file mostly detects opcode-table regressions.
