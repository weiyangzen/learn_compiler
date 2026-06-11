# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-bad-branches.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-bad-branches.s`
- Purpose: negative test for branch range and alignment diagnostics in microMIPS.
- Key config: runs with microMIPS enabled; checks many branch classes including integer, FP, and 16-bit compressed branches.
- Important symbols: errors `branch to misaligned address` and `branch target out of range`.
- Integration role: validates fixup-range checking and alignment rules across all branch encodings.
- Risks/study notes: values are chosen around exact boundaries; `beqz16` has a much smaller range than full-width branches.
