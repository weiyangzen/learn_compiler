# Research: sources/perfetto/src/base/intrusive_tree_unittest.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/intrusive_tree_unittest.cc`
- Purpose: correctness tests for intrusive RB-tree API against direct expectations and `std::set`.
- Important symbols: `Person` traits with key extraction, `IdEntry` for randomized golden comparison.
- Dependencies: `FnvHash`, `<set>`, random engine, gTest typed expectations.
- Integration role: verifies insertion, duplicate rejection, `Find`, iterator order, removal by iterator/object/key, `Size`, and long randomized equivalence with `std::set`.
- Risks/coverage gaps: no explicit balancing invariant checks, but in-order comparisons against `std::set` catch many structural regressions.
- Study notes: `Golden` test stores nodes externally in a vector, matching intrusive ownership expectations.
