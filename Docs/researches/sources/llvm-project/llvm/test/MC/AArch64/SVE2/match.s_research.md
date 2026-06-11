# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/match.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/match.s`
Purpose: positive MC coverage for `match` on byte and halfword forms with varying predicate and Z-register operands. The standard SVE2-only gating and unknown fallback apply. Integration role is encoding/disassembly regression coverage for predicate-generating comparisons. Study note: the examples show that the destination predicate can be high-numbered (`p15`) while the governing restricted predicate is still limited to `p0..p7`.
