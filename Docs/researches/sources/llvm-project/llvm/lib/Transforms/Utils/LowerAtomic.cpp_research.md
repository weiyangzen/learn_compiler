# Research: sources/llvm-project/llvm/lib/Transforms/Utils/LowerAtomic.cpp

Source group: `group-006693-d69862c51cf6`
Grouped report: `Docs/researches/groups/group-006693-d69862c51cf6_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/LowerAtomic.cpp`
Purpose: lowers atomic cmpxchg/RMW operations into plain load/compute/store sequences for environments where true atomicity is intentionally discarded.

Important symbols/configuration:
- `lowerAtomicCmpXchgInst` uses `buildCmpXchgValue` to load original value, compare, select replacement, store, then rebuild the `{old, success}` aggregate result.
- `buildAtomicRMWValue` implements each `AtomicRMWInst::BinOp` with ordinary IR operations, including wrap/saturating and floating-point variants.
- `lowerAtomicRMWInst` creates non-atomic load/store and replaces uses with the original loaded value; enables constrained FP mode when the function has `StrictFP`.

Dependencies:
- Only IR building APIs; no analysis dependencies.

Integration role:
- Utility for late lowering or targets/runtimes that cannot or do not need to preserve atomic semantics.

Risks:
- Semantics are intentionally weaker: synchronization, atomicity, and memory ordering are dropped.
- `lowerAtomicRMWInst` does not preserve alignment/atomic metadata from the original memory ops; this is acceptable only under the pass’s non-preemptible assumption.
- FP RMW lowering depends on builder constrained-FP configuration for strict functions.

Study notes:
- `buildAtomicRMWValue` is the key lookup table for how each atomic opcode is scalarized.
- This file is semantically simple but high impact because it changes concurrency behavior, not just code shape.
