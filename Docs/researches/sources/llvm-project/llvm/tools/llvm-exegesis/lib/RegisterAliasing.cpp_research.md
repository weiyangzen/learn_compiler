# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/RegisterAliasing.cpp

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/RegisterAliasing.cpp`
- Purpose: computes register alias closures and caches them.
- Important symbols:
  - `getAliasedBits()`
  - `RegisterAliasingTracker` constructors for register classes or single physical registers
  - `RegisterAliasingTrackerCache` lazy cache
  - `debugString()`
- Dependencies: LLVM `MCRegAliasIterator`, `BitVector`, `PackedVector`.
- Integration role: underpinning for instruction dependency analysis and register assignment heuristics.
- Risks: `Origins` uses a fixed-width packed vector sized for up to 1024 physical registers.
