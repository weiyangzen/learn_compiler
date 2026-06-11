# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2-exception-return-mclass.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-exception-return-mclass.s`
Purpose: ensures exception-return style instructions (`srsdb`, `rfeia`, `subs pc, lr, #42`) are rejected on M-class Thumb targets. The test is small but ABI-relevant because these instructions intersect exception semantics. Study note: it guards architecture-profile exclusions, not encoding bytes.
