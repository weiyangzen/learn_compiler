# Research: sources/llvm-project/llvm/test/MC/ARM/invalid-vector-index.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/invalid-vector-index.s`
Purpose: checks malformed syntax near `ldrd` produces the specific “immediate value expected for vector index” diagnostic. Important symbol is the broken line `ldrd r6, r7 [r2, #15]`. Integration role is parser error recovery around missing comma/bracket tokens; low-level but useful for diagnostic stability.
