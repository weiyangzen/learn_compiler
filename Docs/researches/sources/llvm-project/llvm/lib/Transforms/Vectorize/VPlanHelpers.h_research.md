# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanHelpers.h

Source group: `group-006701-5857a15ce9dc`
Grouped report: `Docs/researches/groups/group-006701-5857a15ce9dc_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanHelpers.h`
- Purpose: central utility header for VPlan execution, cost modeling, printing, lane abstraction, and assorted helper types used across vectorization planning and lowering.
- Important symbols/configuration:
  - `getRuntimeVF()` and `VFRange` encode vectorization-factor handling for fixed and scalable vectors.
  - `VPLane` abstracts lane addressing, including scalable “last subvector” addressing via `Kind::{First, ScalableLast}` and runtime lane expression generation.
  - `VPTransformState` is the main codegen state carrier: VP-to-IR value maps, scalar/vector caches, CFG construction state (`VPBB2IRBB`, `DTU`), `LoopInfo`, `AssumptionCache`, `IRBuilderBase`, `VPTypeAnalysis`, and `VPDominatorTree`.
  - `VPCostContext` packages TTI/TLI/cost-model/PSE context and helpers for cost queries, scalarization overhead, masking hacks, and call widening state.
  - `VPSlotTracker` and `VPlanPrinter` support stable/debug-friendly printing of VP values and plans.
  - `canConstantBeExtended()` exposes a legality helper for partial-reduction extension handling.
- Dependencies: broad coupling to `VPlanAnalysis`, `VPlanDominatorTree`, LLVM cost-model APIs, debug info, `ModuleSlotTracker`, loop analyses, and TTI structures.
- Integration role: this header is the glue between abstract VPlan transforms and concrete output IR generation/costing/debugging. `VPTransformState` in particular is the execution-time state model for interpreting a VPlan.
- Risks:
  - `VPTransformState` caches scalar/vector values by `VPValue*`; correctness depends on stable recipe/value identities across transforms.
  - `VPLane::mapToCacheIndex()` packs scalable “last lanes” into an alternate index space; misuse would alias cached scalars.
  - This header is high fan-in: changes here can affect analysis, printing, costing, and codegen simultaneously.
- Study notes: the most operational pieces are `VPLane` and `VPTransformState`; the rest is infrastructure. For understanding generated IR, study how scalar and vector values are stored/retrieved and how CFG state is tracked.
