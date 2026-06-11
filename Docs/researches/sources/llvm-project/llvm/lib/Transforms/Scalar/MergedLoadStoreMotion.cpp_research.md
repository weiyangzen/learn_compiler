# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/MergedLoadStoreMotion.cpp

Source group: `group-006680-9345ccef5fb4`
Grouped report: `Docs/researches/groups/group-006680-9345ccef5fb4_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/MergedLoadStoreMotion.cpp`
- Purpose: merges equivalent stores across the two arms of a diamond CFG and sinks them to the join block; comments note load hoisting is no longer implemented here.
- Important symbols/configuration:
  - `MergedLoadStoreMotion` is the implementation class; `SplitFooterBB` controls whether it may split the merge block when it has extra predecessors.
  - `MagicCompileTimeControl` bounds pairwise search work (`Size0 * Size1` style).
  - Key helpers: `isDiamondHead`, `getDiamondTail`, `canSinkFromBlock`, `isStoreSinkBarrierInRange`, `canSinkStoresAndGEPs`, `sinkStoresAndGEPs`, `mergeStores`.
- Dependencies/integration:
  - Relies mainly on `AliasAnalysis`, CFG/block utilities, and local metadata-combine helpers.
  - Pass entry `MergedLoadStoreMotionPass::run` preserves all analyses if unchanged; otherwise preserves CFG analyses only when footer splitting is disabled.
- Core behavior:
  - Finds simple “diamond” control flow: conditional header, two single-predecessor/single-successor arms, common tail.
  - Searches reverse through one arm for simple stores and tries to find a must-alias matching store in the other arm.
  - Ensures no throwing/modref barrier appears after either store before the branch.
  - Replaces the pair with one sunk store in the join block, creating a PHI for differing stored values and optionally cloning a shared GEP when pointer operands are structurally identical but distinct.
- Risks:
  - Only handles simple stores and narrow diamond shapes; no generalized region handling.
  - Pointer-expression support is limited to identical one-use GEPs.
  - Metadata/flags are merged conservatively; type mismatches are handled with bit/pointer casts, which is correct only under the checked castability conditions.
- Study notes:
  - The pass is small but highly shape-driven; read `mergeStores` first, then the legality helpers.
  - The “NOTE” in the header is current implementation guidance: store sinking remains, load hoisting does not.
