# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/MorphOps.cpp

## Purpose
This file implements the high-level Linalg morphing pass that orchestrates conversions between named ops, category ops such as `linalg.elementwise`, and generic ops. The file itself is mostly a pass driver that selects which pattern families to add based on pass options.

## Important APIs/data structures
The pass is `LinalgMorphOpsPass`, generated from `LINALGMORPHOPSPASS`. It uses options such as `namedToCategory`, `namedToGeneric`, `categoryToGeneric`, `genericToNamed`, and `genericToCategory`.

It calls `populateLinalgNamedToElementwisePatterns`, `populateLinalgNamedOpsGeneralizationPatterns`, and `populateLinalgGenericOpsSpecializationPatterns`. For generic lifting, it configures `GenericOpSpecializationOptions` and sets `emitCategoryOps`.

## Control Flow
`runOnOperation` creates a `RewritePatternSet`. For lowering paths, it adds named-to-elementwise patterns when requested and named/category-to-generic generalization patterns when requested. For lifting paths, it adds generic specialization patterns, optionally emitting category ops instead of only named ops. Finally it applies all selected patterns greedily and signals pass failure if the greedy rewrite driver fails.

## Dependencies
The file includes complex, math, Linalg IR, Linalg interfaces, Linalg passes, Linalg transforms, pattern matching, and the greedy rewrite driver. Complex and math dialect headers support generated or specialized elementwise/named operation patterns.

## Integration Points
This pass is an integration point tying together the more focused transform files in this group. It can drive named-to-elementwise conversion, generalization to `linalg.generic`, or specialization back toward named/category forms depending on options.

## Risks
Because multiple pattern families may be enabled together, rewrite ordering and greedy convergence matter. The pass delegates all semantic checks to the populated patterns; this file does not enforce compatibility between option combinations beyond selecting pattern sets.

## Test/build signals
Tests should run the morphing pass with each option combination: named to category, named/category to generic, generic to named, and generic to category. Failure signals are mostly greedy rewrite failures or missing dialect/pattern registrations.
