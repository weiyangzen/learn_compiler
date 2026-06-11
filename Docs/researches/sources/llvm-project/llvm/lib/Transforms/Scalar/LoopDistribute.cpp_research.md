# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopDistribute.cpp

Source group: `group-006676-66a478ce4095`
Grouped report: `Docs/researches/groups/group-006676-66a478ce4095_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopDistribute.cpp`
- Purpose: function pass that distributes an innermost loop into multiple sequential loops to isolate dependence cycles and enable vectorization of the remaining partitions.
- Important symbols/configuration:
  - Metadata names: `llvm.loop.distribute.followup_*`, `llvm.loop.isdistributed`, and forced-enable metadata `llvm.loop.distribute.enable`.
  - CLI knobs: `enable-loop-distribute`, `loop-distribute-verify`, `loop-distribute-non-if-convertible`, SCEV runtime-check thresholds.
  - `InstPartition`: holds seeded instructions for one partition, computes transitive def-use closure, clones loop, remaps instructions, and deletes non-member instructions from the cloned copy.
  - `InstPartitionContainer`: manages partition creation/merging, duplicate-load avoidance, cloning order, partition-ID mapping, and pointer-to-partition classification for runtime checks.
  - `MemoryInstructionDependences`: converts backward dependence ranges into a sweep structure to mark cyclic regions in program order.
  - `LoopDistributeForLoop::processLoop`: main pipeline: validate loop, use `LoopAccessInfo` dependence data to seed partitions, merge heuristically, populate dependencies, avoid duplicated loads, optionally version loop with runtime disambiguation, clone loops, strip unused instructions, emit remarks.
- Dependencies:
  - Strongly tied to `LoopAccessAnalysis`/`LoopAccessInfoManager`, including dependence checker and runtime pointer checking.
  - Uses `LoopVersioning` for alias/SCEV runtime checks.
  - Needs `LoopInfo`, `DominatorTree`, `ScalarEvolution`, `OptimizationRemarkEmitter`.
- Integration role: preprocessing for vectorization; isolates sequential/cyclic memory regions from coincident ones while preserving memory order.
- Risks/limitations:
  - Innermost, simplified, rotated loops with a single exit block only.
  - Only acts when memory ops are not already vectorizable and unsafe dependences exist.
  - Load duplication is disallowed and may force partition merging, collapsing opportunities.
  - Runtime-check complexity is capped; convergent operations block versioning-based distribution.
  - Transform is experimental and globally disabled unless forced or flag-enabled.
- Study notes:
  - The partitioning logic is the heart: cyclic partitions track active backward dependences, then non-memory dependencies are pulled in via transitive closure.
  - `includeOnlyCrossPartitionChecks` is a useful detail: runtime checks are pruned to alias pairs that actually cross partition boundaries.
  - Follow cloning in reverse order inside `cloneLoops`; it preserves original loop plus prepended clones.
