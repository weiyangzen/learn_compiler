# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2-ldrexd-strexd.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-ldrexd-strexd.s`
Purpose: checks encoding of Thumb `ldrexd`/`strexd` on A/R profiles and their rejection on v7M. Important dependencies are multiple architecture triples and the `!armv*m` predicate. Study note: this is one of several files distinguishing M-profile from A/R exclusives.
