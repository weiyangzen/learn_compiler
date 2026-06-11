# Research: sources/llvm-project/llvm/test/MC/ARM/neon-shiftaccum-encoding.s

Source group: `group-006908-315ad755b6f6`
Grouped report: `Docs/researches/groups/group-006908-315ad755b6f6_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-shiftaccum-encoding.s`
Purpose: targeted test for accumulating and rounding shift-accumulate families `vsra` and `vrsra`, plus insert-right/insert-left `vsri`/`vsli`, with explicit-source and implied-destination forms. Important symbols/config: checks many nontrivial immediates, varied register numbers, and both `d` and `q` classes to catch bitfield placement bugs in encodings. Dependencies/integration: overlaps conceptually with `neon-shift-encoding.s` but focuses on accumulator-style forms where destination/source register placement differs. Risks/study notes: good for spotting operand-field mixups because many cases permute register numbers asymmetrically; still only positive-path coverage.
