# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-patfrag-root.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-patfrag-root.td`
Purpose: tests combiner pattern fragments with multiple alternatives, where the fragment’s root can be any of several instructions. `MatchFooPerms` has three alternatives involving `G_ZEXT`, `G_TRUNC`, and `G_FPEXT`; `Test0` applies the same rewrite from each. Role: ensures patfrag-root permutations are expanded into separate rule instances with correct rooted instructions. Risk/study note: root selection inside patfrags directly impacts matcher explosion.
