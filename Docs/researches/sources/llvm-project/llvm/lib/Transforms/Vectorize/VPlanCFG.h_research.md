# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanCFG.h

Source group: `group-006700-24c5992b68d0`
Grouped report: `Docs/researches/groups/group-006700-24c5992b68d0_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanCFG.h`
Purpose: graph-traits and traversal utilities for VPlan CFGs, including region-aware deep traversal and shallow traversal that treats regions opaquely.

Important symbols/configuration:
- `VPHierarchicalChildrenIterator<BlockPtrTy, Forward>` is the key abstraction. It makes a region expose only its entry on forward traversal or only its exiting block on reverse traversal, while exit/entry blocks implicitly inherit enclosing-region outgoing edges.
- `VPBlockDeepTraversalWrapper` and `VPBlockShallowTraversalWrapper` select traversal semantics.
- `GraphTraits` specializations exist for deep wrappers, shallow wrappers, `VPBlockBase*`, `Inverse<VPBlockBase*>`, and `VPlan*`.
- Utility helpers:
  - `vp_depth_first_shallow`
  - `vp_depth_first_deep`
  - `vp_rpo_plain_cfg_loop_body`

Dependencies:
- Built on `VPlan.h`, `VPlanUtils.h`, and LLVM graph/iterator infrastructure (`GraphTraits`, `DepthFirstIterator`, `PostOrderIterator`).

Integration role:
- Supplies the traversal semantics used by generic LLVM graph algorithms, including dominance and analyses that must respect hierarchical regions.
- The deep traversal rule is specifically tuned so reverse post-order visits all blocks inside a region before successors outside the region.

Risks:
- Traversal behavior depends on subtle region invariants: entry/exiting blocks, empty successor/predecessor handling via climbing to parents, and special treatment of exit blocks.
- `vp_rpo_plain_cfg_loop_body` assumes a pre-region/plain VPlan loop shape and derives `Middle` structurally; misuse on transformed CFGs would be fragile.
- The implicit successor/predecessor inheritance for region boundaries is non-obvious and can surprise new analyses if they expect raw local CFG edges only.

Study notes:
- Distinguish “deep” traversal from `GraphTraits<VPBlockBase*>`: both use hierarchical children, but the wrappers communicate intent and are used by analyses differently.
- If an analysis needs region contents before external continuation, use the deep traversal utilities; if it wants region blocks as opaque nodes, use shallow traversal or plain block graph traits.
