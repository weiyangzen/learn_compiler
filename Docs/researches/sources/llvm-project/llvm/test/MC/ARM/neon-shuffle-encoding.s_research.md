# Research: sources/llvm-project/llvm/test/MC/ARM/neon-shuffle-encoding.s

Source group: `group-006908-315ad755b6f6`
Grouped report: `Docs/researches/groups/group-006908-315ad755b6f6_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-shuffle-encoding.s`
Purpose: covers shuffle/permutation instructions `vext`, `vtrn`, `vuzp`, and `vzip`, including alternate size/type suffix aliases and two-operand `vext` forms that imply destination reuse. Important symbols/config: `vext` tests immediate extraction offsets by byte/halfword/word granularity; `vtrn` alias checks show that `i/u/p/f` suffix families canonicalize onto the same opcode for a given width. Dependencies/integration: depends on parser alias tables, register-list/register-pair handling, and shuffle opcode encoding. Risks/study notes: valuable for suffix-normalization behavior; note that `vzip.32 d2, d3` and `vuzp.32 d2, d3` are both checked as canonical `vtrn.32`, illustrating assembly-level alias collapsing.
