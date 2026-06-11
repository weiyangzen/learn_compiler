# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanDominatorTree.h

Source group: `group-006701-5857a15ce9dc`
Grouped report: `Docs/researches/groups/group-006701-5857a15ce9dc_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanDominatorTree.h`
- Purpose: adapts LLVM’s generic dominator/post-dominator infrastructure to `VPBlockBase` so VPlan CFG transforms can ask dominance questions without lowering back to IR.
- Important symbols:
  - `DomTreeNodeTraits<VPBlockBase>` defines VPlan entry/parent hooks for generic dom-tree construction.
  - `VPDominatorTree : DominatorTreeBase<VPBlockBase, false>` recalculates from a `VPlan` and exposes block-level `properlyDominates`; it also declares a recipe-level overload.
  - `VPPostDominatorTree` is the post-dominator analogue.
  - `VPDomTreeNode` plus `GraphTraits` specializations enable traversal/printing utilities over the dom tree.
- Dependencies: `VPlan.h`, `VPlanCFG.h`, `llvm/IR/Dominators.h`, `GenericDomTree.h`, and `GenericDomTreeConstruction.h`.
- Integration role: used directly by construction/predication logic to canonicalize headers/latches, sink/hoist recurrence users, detect reusable block masks, and reason about structured loop regions entirely in VPlan space.
- Risks:
  - This header only promises recipe-level dominance via a custom overload; callers must understand the distinction between block dominance and intra-block recipe order.
  - Analysis is for “a single level” of VPlan H-CFG; nested-region assumptions need care.
- Study notes: pair this with the uses in `VPlanConstruction.cpp` and `VPlanPredicator.cpp`; those call sites reveal the intended semantics more clearly than this declaration-only header.
