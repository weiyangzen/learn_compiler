# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/revd.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/revd.s`
- Purpose: positive tests for `revd z?.q, p?/m, z?.q`.
- Important symbols/config: only `.q` forms are present; checks feature gating, encoding, and unknown disassembly without SME.
- Dependencies/integration: standard MC round-trip pipeline.
- Risks/study notes: the narrow scope suggests `revd` currently has a single legal width/shape in this test subset.
