# Research: sources/llvm-project/llvm/test/MC/Mips/macro-sne.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-sne.s`
- Purpose: tests `sne` pseudo lowering for register, zero, and immediate operands.
- Key config: MIPS32 vs MIPS64 only differ in `addiu`/`daddiu` for `-1`.
- Important symbols: `xor/xori`, `sltu $dst, $zero, $dst`, zero-special optimizations.
- Integration role: verifies boolean “not equal” synthesis.
- Risks/study notes: immediate `0` collapses to nonzero test; `-1` uses add-one then nonzero test instead of loading a full constant.
