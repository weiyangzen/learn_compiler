# Research: sources/llvm-project/llvm/lib/Transforms/IPO/FunctionSpecialization.cpp

Source group: `group-006646-2f73ac999a57`
Grouped report: `Docs/researches/groups/group-006646-2f73ac999a57_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/FunctionSpecialization.cpp`
Purpose: IPO pass that clones functions for constant actual arguments so SCCP/constant folding can propagate across call boundaries, reduce code/latency, and sometimes expose indirect-call inlining.

Important symbols/configuration:
- `cl::opt` knobs gate aggressiveness: `ForceSpecialization`, `MaxClones`, PHI/discovery limits, `MinFunctionSize`, code-size/latency/inlining thresholds, `SpecializeOnAddress`, `SpecializeLiteralConstant`.
- `InstCostVisitor` estimates specialization benefit by tracking known constants, folding instructions, estimating dead basic blocks from `switch`/`br`, and computing code-size plus latency savings.
- `findSpecializations` builds `SpecSig` candidates from constant call operands, deduplicates them, and computes profitability.
- `createSpecialization` clones a candidate, forces internal linkage, seeds `SCCPSolver` with specialized args, and tracks the clone.
- `updateCallSites` retargets matching calls to best clones and marks originals dead when fully specialized and not address-taken.
- `promoteConstantStackValues` turns promotable stack-stored constants into internal globals to unlock recursive/multi-iteration specialization.
- `removeSSACopy`/`cleanUpSSA` strip SCCP-inserted bitcasts that would otherwise block later analysis.

Dependencies:
- Relies on `SCCPSolver`, `CodeMetrics`, `TargetTransformInfo`, `InlineCost`, `ConstantFold*`, `InstructionSimplify`, `BlockFrequencyInfo`, and function/profile metadata.
- Profitability mixes SCCP-derived lattice info with TTI code-size/latency costs and inline heuristics.

Integration role:
- Sits after or alongside IPSCCP-style analysis, using solver executability/lattice state to find constant arguments and then reruns solver after cloning/callsite rewrites.
- Feeds downstream simplification by creating internally linked clones with constant formal parameters.

Risks:
- Heuristics are highly tunable; bad thresholds can cause code-size blowup or missed profitable clones.
- Recursive handling depends on stack-value promotion and repeated solver passes; this is subtle and could miss opportunities or create extra globals.
- `updateCallSites` picks the highest-score matching specialization, so overlapping signatures rely on score ordering rather than a more explicit dominance rule.
- Address-based specialization is intentionally restricted because specializing on mutable global addresses is unsafe unless opt-in.

Study notes:
- The pass is mostly “candidate discovery + cost model + clone/retarget + SCCP rerun.”
- `InstCostVisitor` is the hardest part: it approximates what constant propagation will delete before actually cloning.
- Good entry points for tracing are `run()`, `findSpecializations()`, `createSpecialization()`, and `updateCallSites()`.
