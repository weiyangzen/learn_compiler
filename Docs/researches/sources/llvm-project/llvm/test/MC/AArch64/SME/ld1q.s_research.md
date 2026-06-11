# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/ld1q.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1q.s`
- Purpose: positive tests for `ld1q`.
- Important symbols/config: covers horizontal/vertical variants, brace/no-brace syntax, `[xN, xM, lsl #4]`, `[sp]`.
- Dependencies/integration: encoding/disassembly round-trip plus SME gating.
- Risks/study notes: `.q` expands tile namespace to `za0-za15`; all tested offsets are zero because that is the only legal value.
