# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanAnalysis.cpp

Source group: `group-006700-24c5992b68d0`
Grouped report: `Docs/researches/groups/group-006700-24c5992b68d0_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanAnalysis.cpp`
Purpose: concrete analyses over VPlan, mainly scalar type inference, ephemeral-recipe discovery, recipe-level dominance, and register-usage estimation.

Important symbols/configuration:
- `VPTypeAnalysis::inferScalarType*` handles recipe-specific scalar type derivation for `VPBlendRecipe`, `VPInstruction`, `VPWidenRecipe`, and `VPReplicateRecipe`, with a cached bottom-up/top-down scheme.
- `TypeSwitch` in `inferScalarType` dispatches across VPlan recipe families; some values are expected to already carry scalar types.
- `collectEphemeralRecipesForVPlan` marks recipes reachable backward from `llvm.assume`-like replicated intrinsics when all users stay ephemeral and no side effects exist.
- `VPDominatorTree::properlyDominates` refines block dominance with intra-block recipe order.
- `calculateRegisterUsageForPlan` estimates live interval pressure per VF using reverse post-order over the vector loop region, `VPTypeAnalysis`, target register classes, and scale-factor-aware vector widths.

Dependencies:
- Uses `VPlanCFG.h` deep traversal/RPO behavior, `VPlanPatternMatch` for assume matching, `VPlanHelpers`/`VPlanDominatorTree`, `ScalarEvolution`, `TargetTransformInfo`, and IR pattern match support.
- Relies on helper predicates such as `vputils::onlyScalarValuesUsed` and `vputils::getVFScaleFactor`.

Integration role:
- Feeds optimization heuristics: type info for recipes lacking intrinsic type storage, ephemeral cleanup eligibility, dominance checks for transforms, and register pressure estimates for VF selection/costing.
- Register usage logic explicitly ties VPlan-level liveness to target register-class costs.

Risks:
- Type inference is assert-heavy and incomplete by design; unsupported opcodes hit `llvm_unreachable`, so adding new recipe/opcode forms requires updating this file.
- Several inference paths assume homogeneous operand types or specific operand positions, especially for `VPInstruction` custom opcodes and replicated calls/selects.
- Register-usage estimation is approximate: it ignores some non-recipe live-ins, skips artificial values, and treats several cases as scalar-only based on helper predicates.
- Live interval construction depends on traversal order and implicit uses, including special handling for `VPWidenIntOrFpInductionRecipe` at loop exit.

Study notes:
- The type analysis reveals which recipes are considered “typed by construction” versus inferred later.
- The register-pressure algorithm is interval-based, not SSA-precise; focus on how `OpenIntervals`, `Ends`, loop invariants, and scaled VF adjustments interact.
