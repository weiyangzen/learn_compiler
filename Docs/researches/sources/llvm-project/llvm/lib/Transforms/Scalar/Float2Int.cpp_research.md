# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/Float2Int.cpp

Source group: `group-006673-4e9ce6764dbf`
Grouped report: `Docs/researches/groups/group-006673-4e9ce6764dbf_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/Float2Int.cpp`
Implements `Float2IntPass`, a function pass that rewrites losslessly-integer-valued FP subgraphs into integer IR. It seeds from FP-to-int roots (`FPToUI`, `FPToSI`, supported `FCmp`), walks backward over defs to collect a transformable region, computes `ConstantRange` facts forward, then validates each equivalence-class partition before rewriting and deleting the old FP instructions.

Important symbols/configuration:
- `MaxIntegerBW` (`float2int-max-integer-bw`, default `64`) caps considered integer width.
- `mapFCmpPred`, `mapBinOpcode` map FP ops/preds onto integer equivalents.
- State: `Roots`, `SeenInsts`, `ConvertedInsts`, `ECs`, `Ctx`.
- Range sentinels: `badRange()` uses full set as poison/failure; `unknownRange()` uses empty set as “not computed yet”.
- Main phases: `findRoots()`, `walkBackwards()`, `walkForwards()`, `validateAndTransform()`, `convert()`, `cleanup()`.

Dependencies/integration:
- Uses `DominatorTree` to skip unreachable blocks and avoid malformed IR in dead code.
- Uses `ConstantRange`, `APFloat`, `APSInt`, `DataLayout`, `IRBuilder`.
- New PM entrypoint preserves CFG analyses on change.

Risks/limitations:
- Explicit `FIXME` for `select` and `phi`; unsupported nodes poison a region.
- Handles only scalar FP values; vectors are skipped.
- Signedness is coarse: `FCmp` maps to signed integer predicates, and conversion logic assumes representable signed ranges.
- Constant handling rejects non-finite values and negative zero unless `nsz` semantics allow it.
- Safety depends on every non-root user being inside the seen subgraph; otherwise transformation is abandoned.

Study notes:
- The two-phase walk avoids recursive DFS blowup and lets range computation happen def-before-use.
- `UIToFP`/`SIToFP` are treated as clean termination points: they seed an integer range but are themselves rewritten to integer extends/truncs inside the converted region.
- Actual bitwidth choice is derived from the unioned range and target legal integer types, then checked against FP mantissa precision to preserve exactness.
