# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/Reassociate.cpp

Source group: `group-006682-e91d2e01fe82`
Grouped report: `Docs/researches/groups/group-006682-e91d2e01fe82_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/Reassociate.cpp`
- Purpose: implements LLVM’s scalar reassociation pass for associative/commutative expressions, primarily to improve constant folding, CSE/GCSE, LICM, PRE, and loop motion by reordering expression trees into a canonical, profitability-driven shape.

- Important symbols/configuration:
  - `ReassociatePass::BuildRankMap`, `getRank`, `canonicalizeOperands`: establish the ordering heuristic. Constants/globals rank `0`, args rank above that, and instructions are ranked from reverse postorder so loop-local values tend to sink later.
  - `LinearizeExprTree` and `RewriteExprTree`: core destructive normalize/rebuild pair. Trees are flattened into weighted leaves, optimized, then written back into reused or newly created IR nodes.
  - `OptimizeExpression` dispatches to `OptimizeAndOrXor`, `OptimizeXor`, `OptimizeAdd`, `OptimizeMul`.
  - `XorOpnd` plus `CombineXorOpnd` implements bitwise-specific xor simplifications such as combining `x|C` / `x&C` forms.
  - `RemoveFactorFromExpression`, `FindSingleUseMultiplyFactors`, `buildMinimalMultiplyDAG`: factor common multiplicative structure and rebuild cheaper multiply DAGs.
  - `BreakUpSubtract`, `NegateValue`, `LowerNegateToMultiply`, `ConvertShiftToMul`, `convertOrWithNoCommonBitsToAdd`: canonicalization steps that expose more reassociation opportunities.
  - `UseCSELocalOpt` gates a local-CFG restriction on pair-based CSE reordering.
  - Statistics: `NumChanged`, `NumAnnihil`, `NumFactor`.

- Dependencies:
  - Heavy use of `PatternMatch`, `ValueTracking`, `ConstantFolding`, `Local.h`, `APInt/APFloat`, and CFG/postorder utilities.
  - Relies on instruction flags semantics: fast-math flags, `nsw`/`nuw`, poison/undef behavior, and dominance-safe instruction motion.

- Integration role:
  - Runs per function, builds rank and pair maps once, walks RPO-reachable blocks, optimizes instructions, then reprocesses a `RedoInsts` worklist to catch newly exposed opportunities and erase dead IR.
  - Exposes both new PM (`ReassociatePass::run`) and legacy PM (`ReassociateLegacyPass`) entry points.

- Risks:
  - `LinearizeExprTree` is intentionally destructive; correctness depends on always rebuilding or replacing the root afterward.
  - Overflow/fast-math flag preservation is delicate; several paths explicitly recompute or clear flags.
  - There are many unreachable/self-referential-code guards, which suggests malformed or dead IR can easily break naive reasoning.
  - Profitability is heuristic-driven (`PairMap`, local CSE option, multiply DAG thresholding), so compile-time vs. optimization tradeoffs matter.

- Study notes:
  - Read this as a pipeline: canonicalize local forms first, linearize, fold/factor globally, then rewrite.
  - The rank heuristic and `PairMap` heuristic are separate: one mostly shapes motion/locality, the other biases toward exposing reusable subexpressions.
  - The pass mixes algebraic simplification with IR-structure repair; dead instruction cleanup is part of the algorithm, not a post-pass nicety.
