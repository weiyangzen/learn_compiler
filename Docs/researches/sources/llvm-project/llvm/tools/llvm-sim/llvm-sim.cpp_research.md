# Research: sources/llvm-project/llvm/tools/llvm-sim/llvm-sim.cpp

Source group: `group-007217-1b822b57676c`
Grouped report: `Docs/researches/groups/group-007217-1b822b57676c_research.md`

## `sources/llvm-project/llvm/tools/llvm-sim/llvm-sim.cpp`
- CLI for finding similar IR regions in a module and exporting them as JSON. It parses a single IR file, numbers every instruction in module order, runs `IRSimilarityIdentifier::findSimilarity`, and serializes each similarity group as `{start,end}` instruction ranges.
- Important symbols: `getPositionInModule`, `exportToFile`, `SimilarityGroupList`, and the `DenseMap<Instruction*, unsigned>` numbering. Risk/study note: output is position-based, not source-location-based, so downstream consumers must interpret ranges relative to the exact analyzed module ordering.
