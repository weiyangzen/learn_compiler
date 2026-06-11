# Research: sources/llvm-project/llvm/test/MC/Mips/macro-sle64.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-sle64.s`
- Purpose: 64-bit immediate coverage for `sle/sleu`.
- Key config: MIPS32 rejection, MIPS64 acceptance.
- Important symbols: `ori 32768`, `dsll 17`, `slt/sltu`, `xori 1`.
- Integration role: same gating pattern as other `*64` pseudo-comparison tests.
- Risks/study notes: ensures 64-bit immediate synthesis works for less-or-equal pseudos, not just greater-than variants.
