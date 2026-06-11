# Research: sources/llvm-project/llvm/test/Transforms/PGOProfile/Inputs/remap.map

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/PGOProfile/Inputs/remap.map`
Purpose: profile remapping input for PGO tests. Important format: symbolic equivalence lines of form `name <from> <to>` and `type <from> <to>`, mapping mangled names such as `3foo` to `N3foo6detailE`. Dependencies/integration: consumed by profile remapper logic to merge semantically equivalent names across binaries. Risks/study notes: comments explain intent; correctness depends on exact mangled spellings.
