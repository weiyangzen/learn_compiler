# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlan.h

Source group: `group-006700-24c5992b68d0`
Grouped report: `Docs/researches/groups/group-006700-24c5992b68d0_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlan.h`
Purpose: core VPlan IR for LLVM loop vectorization. It defines the hierarchical CFG (`VPBlockBase`, `VPBasicBlock`, `VPRegionBlock`), the recipe/value system (`VPRecipeBase`, `VPSingleDefRecipe`, `VPValue`-based defs/users), and the top-level `VPlan` container that holds vectorization candidates, live-ins, VF/UF sets, loop-region state, and execution/cost hooks.

Important symbols/configuration:
- `VPBlockBase` models CFG topology, parent region nesting, and plan ownership; hierarchical predecessor/successor helpers are central for region-aware traversals.
- `VPRecipeBase` is the polymorphic execution/cost/cloning unit; `VPRecipeTy` and `VP_CLASSOF_IMPL` encode custom RTTI over many recipe subclasses.
- `VPIRFlags` is a packed flag carrier for compare predicates, wrap flags, FMF, GEP nowrap, reduction flags, etc.; `static_assert(sizeof(VPIRFlags) <= 3)` makes layout size an ABI-sensitive constraint.
- `VPIRMetadata` preserves only propagatable IR metadata and supports intersection/clone/apply.
- `VPInstruction` extends LLVM opcodes with VPlan-only opcodes such as `ActiveLaneMask`, `BranchOnTwoConds`, `AnyOf`, `FirstActiveLane`, `MaskedCond`, `WideIVStep`, `VScale`.
- Recipe families cover widening, replication, interleaving, reductions, induction/header PHIs, memory ops, SCEV expansion, branch-on-mask, and expression grouping.
- `VPlan` tracks vector loop structure, scalar-header/exit wrappers, trip count symbols, live-in `VPIRValue`s, applicable VFs/UFs, and block allocation ownership.

Dependencies:
- Heavy dependence on LLVM IR and analysis types: `Instruction`, `PHINode`, `FastMathFlags`, `InductionDescriptor`, `InterleaveGroup`, `MemoryLocation`, `RecurrenceDescriptor`, `InstructionCost`, `ElementCount`.
- Depends on `VPlanValue.h` for the value/def-use substrate and on LLVM ADT containers/iterators for ownership and traversal patterns.

Integration role:
- This header is the central schema consumed by planning, analysis, cost modeling, plan-to-IR lowering, and CFG/dominator utilities.
- Many methods are declaration-only here (`execute`, `computeCost`, cloning, printing), so behavior is split across implementation files but the object model and invariants are fixed here.

Risks:
- Strong invariant pressure: many asserts assume exact parentage, unique predecessor/successor membership, PHI ordering, correct mask placement, and recipe/result type setup.
- Some recipes intentionally cannot execute and must be expanded/decomposed first (`VPWidenIntOrFpInductionRecipe`, `VPExpressionRecipe`, `VPExpandSCEVRecipe`, several EVL clones), so pass ordering matters.
- Type migration is incomplete: `getScalarTypeOrInfer` is a temporary fallback, meaning some recipes rely on analysis rather than intrinsic typing.
- Several `computeCost` methods still return `0` with TODOs, so consumers must tolerate partial cost-model coverage.
- `VPIRFlags` packed-union logic is space-efficient but brittle if new flag kinds or opcode mappings are added inconsistently.

Study notes:
- Read this as three layers: CFG (`VPBlockBase`/regions), recipe/value graph (`VPRecipeBase` subclasses), then plan container (`VPlan`).
- The execution model is “plan recipes generate IR later”; many classes encode transformation intent rather than immediate IR semantics.
- Header PHI recipes and reduction style (`RdxOrdered`, `RdxInLoop`, `RdxUnordered`) are especially important for tail folding and in-loop reductions.
