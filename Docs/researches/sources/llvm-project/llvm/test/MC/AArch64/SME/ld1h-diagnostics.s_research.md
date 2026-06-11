# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/ld1h-diagnostics.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1h-diagnostics.s`
- Purpose: negative tests for `ld1h`.
- Important symbols/config: accepted tiles are `za[0-1]{h,v}.h`, lane range `0-7`, required index shift `lsl #1`, predicate must be `p0-p7/z`.
- Dependencies/integration: MC diagnostic checks.
- Risks/study notes: this file shows the consistent scaling rule across `ld1*`: lane count decreases and required memory shift increases with element width.
