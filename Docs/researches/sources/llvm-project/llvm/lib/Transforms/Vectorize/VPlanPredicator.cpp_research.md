# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanPredicator.cpp

Source group: `group-006701-5857a15ce9dc`
Grouped report: `Docs/researches/groups/group-006701-5857a15ce9dc_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanPredicator.cpp`
- Purpose: if-converts VPlan loop CFG into masked straight-line form by computing edge/block masks, replacing non-header phis with blends, masking instructions, and then linearizing the loop body.
- Core class: `VPPredicator` owns a `VPBuilder`, `VPDominatorTree`, `VPPostDominatorTree`, and caches for edge masks and block-entry masks. This avoids recomputing recursive predicates and keeps recipe growth manageable.
- Important logic:
  - `createEdgeMask()` derives an edge predicate from the source block mask and terminator semantics. Conditional branches use the branch condition or its negation; switches delegate to `createSwitchEdgeMasks()`. Logical masking uses `createLogicalAnd` to avoid poison-triggered UB from bitwise `and`.
  - `createBlockInMask()` ORs unique incoming edge masks, but reuses the immediate dominator’s mask when the block post-dominates it.
  - `createSwitchEdgeMasks()` groups cases by destination, ORs same-destination compares, and synthesizes the default mask as the negation of all non-default conditions.
  - `convertPhisToBlends()` replaces non-header `VPPhi` recipes with `VPBlendRecipe`s; degenerate all-equal/non-poison phis are simplified away.
- Entry transform: `VPlanTransforms::introduceMasksAndLinearize()` skips outer-loop VPlans, traverses the vector-loop region in reverse post-order, computes masks, applies them to `VPInstruction`s, removes multi-successor terminators, disconnects CFG edges, and reconnects blocks into a serial chain.
- Dependencies: `VPRecipeBuilder`, `VPlanCFG`, `VPlanDominatorTree`, `VPlanPatternMatch`, `VPlanUtils`, and LLVM post-order traversal utilities.
- Integration role: this is the bridge from structured CFG VPlan to a predicated/linearized form suitable for later vector code generation when control flow must be expressed as masks instead of branches.
- Risks:
  - Correctness depends on mask caching and dominance/post-dominance assumptions; bad reuse would silently predicate blocks incorrectly.
  - Switch handling is more complex than branches and must preserve default-destination semantics, including duplicate-case destinations.
  - Linearization erases branch structure after masks are attached; any later pass expecting original CFG shape would break.
- Study notes: the poison-avoidance comment in `createEdgeMask()` is important. The transform’s mental model is “compute entry masks first, then replace phi merges with masked selects, then flatten control flow.”
