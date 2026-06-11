# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopVectorizationPlanner.h

Source group: `group-006698-f7cd1c88228d`
Grouped report: `Docs/researches/groups/group-006698-f7cd1c88228d_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopVectorizationPlanner.h`
Purpose: declares the planner-side interfaces and data structures for VPlan-based loop vectorization, including the `VPBuilder` helper, vectorization-factor records, fixed/scalable VF pairing, VF-selection context, and the `LoopVectorizationPlanner` orchestration API.

Important symbols/configuration:
- `getMaxVScale` and `reportVectorizationInfo` are planner-level utilities shared with the `.cpp`.
- `VPBuilder` is a VPlan IR-construction helper analogous to `IRBuilder`, with insertion-point management and helpers for VP instructions, PHIs, casts, pointer arithmetic, SCEV expansion, memory intrinsics, and RAII insert-point guarding.
- `VectorizationFactor` carries chosen `Width`, vector loop `Cost`, scalar `Cost`, and minimum profitable trip count.
- `FixedScalableVFPair` packages separate fixed and scalable candidate maxima.
- `VFSelectionContext` stores target/legality/planner state and exposes APIs for feasible max VF calculation, masking/gather legality, reduction classification, runtime-check gating, outer-loop VF selection, and minimal bitwidth computation.
- `LoopVectorizationPlanner` is the main orchestrator API: `plan`, `computeBestVF`, `selectInterleaveCount`, `executePlan`, epilogue planning, runtime check attachment, and metadata/profile updates.

Dependencies:
- Includes `VPlan.h`, TTI, instruction-cost support, and forward-declares most legality/planner collaborators.
- Anonymous-namespace forward declaration of `GeneratedRTChecks` indicates planner internals share a private helper type with implementation.
- Header is tightly coupled to LLVM’s VP recipe class hierarchy (`VPInstruction`, `VPPhi`, `VPWidenPHIRecipe`, `VPVectorPointerRecipe`, etc.).

Integration role:
- Defines the public planner surface between legality/cost model/VPlan construction/execution.
- `VPBuilder` provides the low-level abstraction used while constructing VPlans without directly manipulating recipe lists.
- `LoopVectorizationPlanner` encapsulates the end-to-end workflow after legality succeeds.

Risks:
- The header exposes a broad interface surface with strong coupling to both legacy legality state and VPlan internals; refactors in either layer will ripple here.
- `VPBuilder` has many convenience constructors/helpers; correctness depends on insertion-point discipline and callers understanding when values are inserted vs returned detached.
- Comments acknowledge transitional architecture: some cost work still depends on legality state, epilogue handling has temporary workarounds, and VPlan cost infrastructure is not fully standalone.

Study notes:
- Read this header as the contract for planner internals: the `.cpp` files fill in policy, but this file shows the main abstractions.
- `VPBuilder` is especially useful for understanding how LLVM models vectorized IR before lowering back to normal LLVM IR.
- The split between `VFSelectionContext` and `LoopVectorizationPlanner` is deliberate: one narrows legal/target candidate VFs, the other builds/plans/executes VPlans.
