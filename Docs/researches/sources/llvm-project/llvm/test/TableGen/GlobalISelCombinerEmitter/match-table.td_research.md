# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table.td`
Purpose: broad end-to-end combiner test covering opcode gating, feature predicates, custom match/apply C++, `GIDefMatchData`, in-out instruction rewrites, immediate matching, patfrags, and `wip_match_opcode`. Role: acts as a composite regression for generated matcher structure (`canMatchOpcode`, `tryCombineAll`, custom actions, and match-table layout). Risk/study note: because it spans many features, it is a good entry point for understanding the combiner backend’s contract.
