# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/AlignmentFromAssumptions.cpp

Source group: `group-006670-1527e9e33654`
Grouped report: `Docs/researches/groups/group-006670-1527e9e33654_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/AlignmentFromAssumptions.cpp`
- Purpose: raises alignment on loads, stores, and memory intrinsics using `llvm.assume` operand bundles carrying alignment facts.
- Important symbols: `getNewAlignmentDiff`, `getNewAlignment`, `extractAlignmentInfo`, `processAssumption`, and `runImpl`; statistics count changed load/store/memintrinsic alignments.
- Core logic: parses `align` operand bundles from assume calls, converts pointer/alignment/offset to SCEVs, computes relative displacement to each use, and upgrades alignment when the result can be reduced to a stronger power-of-two constant.
- Dependencies: `ScalarEvolution`, `AssumptionCache`, `DominatorTree`, value-tracking (`isValidAssumeForContext`), and IR memory instructions.
- Integration role: function pass under the new PM; preserves CFG analyses and `ScalarEvolutionAnalysis` when changed.
- Risks/study notes: only constant power-of-two alignments in assume bundles are accepted; null/undef assumption pointers are skipped; recursive user traversal follows GEPs and PHIs only, so precision is local and representation-sensitive.
