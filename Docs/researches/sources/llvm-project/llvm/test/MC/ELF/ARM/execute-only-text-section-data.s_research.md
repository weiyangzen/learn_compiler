# Research: sources/llvm-project/llvm/test/MC/ELF/ARM/execute-only-text-section-data.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/ARM/execute-only-text-section-data.s`
Purpose: ensures ordinary `.text` containing bytes stays non-purecode while custom `.text.foo,"axy"` is purecode. Integration is per-section flag isolation.
