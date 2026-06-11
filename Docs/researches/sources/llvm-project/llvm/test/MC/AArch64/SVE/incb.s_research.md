# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/incb.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/incb.s`
Purpose: positive coverage for scalar `incb` aliases and predicate-pattern encodings. Important symbols: default alias collapsing (`incb x0, all` prints as `incb x0`), many `vlN`/numeric pattern encodings, and `mul #16`. Integration role: locks down the pattern-operand encoding map for the byte variant. Risks/study notes: because aliases normalize heavily, printer changes can break many checks even without encoding changes.
