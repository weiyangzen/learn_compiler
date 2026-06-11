# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/RegisterAliasing.h

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/RegisterAliasing.h`
- Purpose: declares register alias tracking utilities.
- Important symbols:
  - `RegisterAliasingTracker::sourceBits()/aliasedBits()/getOrigin()`
  - `RegisterAliasingTrackerCache`
  - inline `remove(BitVector&, const BitVector&)`
- Integration role: low-level utility layer used heavily by `MCInstrDescView` and snippet generators.
- Study notes: reserved registers are filtered at cache-construction time, not per query.
