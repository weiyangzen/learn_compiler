# Research: sources/llvm-project/llvm/test/MC/Mips/macro-li-bad.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-li-bad.s`
- Purpose: diagnostic test for `li` rejecting 64-bit immediates beyond 32-bit range.
- Key config: runs 32-bit and 64-bit triples/ABIs, but both expect `expected 32-bit immediate`.
- Important symbols: single failing case `li $5, 0x100000000`.
- Integration role: locks parser/semantic validation for `li`, separate from `la`.
- Risks/study notes: even on 64-bit triples, `li` here is defined as 32-bit immediate-only at the assembler macro layer.
