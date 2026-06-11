# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/LowerAllowCheckPass.cpp

Source group: `group-006667-8ca81f05f9f3`
Grouped report: `Docs/researches/groups/group-006667-8ca81f05f9f3_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/LowerAllowCheckPass.cpp`

Purpose: lowers `llvm.allow_*` intrinsics to constant booleans, using profile hotness, random sampling, or sanitizer function attributes to decide whether a check remains enabled.

Important symbols/configuration:
- CLI knobs:
  - `lower-allow-check-percentile-cutoff-hot`
  - `lower-allow-check-random-rate`
- `LowerAllowCheckPass::Options` drives per-kind cutoffs for `allow_ubsan_check` and `allow_runtime_check`.
- `NumChecksTotal` / `NumChecksRemoved` statistics.
- `RemarkInfo` plus `emitRemark` generate optimization remarks for removed vs allowed checks.

Dependencies and mechanics:
- Lazily pulls analyses only if needed:
  - `BlockFrequencyAnalysis`
  - `ProfileSummaryAnalysis` via `ModuleAnalysisManagerFunctionProxy`
  - `OptimizationRemarkEmitterAnalysis`
- `ShouldRemoveHot` checks whether the parent block is within a hot percentile.
- `ShouldRemoveRandom` uses module RNG seeded by function name and a Bernoulli distribution.
- Handles intrinsics:
  - `allow_ubsan_check`
  - `allow_runtime_check`
  - `allow_sanitize_address`
  - `allow_sanitize_thread`
  - `allow_sanitize_memory`
  - `allow_sanitize_hwaddress`
- Replaces each intrinsic with `ConstantInt::getBool(...)`, then erases it.

Integration role:
- Converts policy intrinsics into ordinary IR constants before later simplification passes, letting optimizers fold away branches and instrumentation paths.

Risks:
- Random-rate semantics are slightly non-obvious: `ShouldRemoveRandom` returns true when the Bernoulli draw fails, so the configured probability is the probability of keeping unconditional checks, not removing them.
- Hotness decisions depend on profile availability and `getBlockProfileCount`; missing profile data degrades to “not hot”.
- Direct `cast<ConstantInt>` on `allow_ubsan_check` kind assumes frontend/intrinsic contract is already enforced.

Study notes:
- Good example of an IR pass that preserves CFG while still invalidating most other analyses.
- `printPipeline` serializes pass options verbosely, one cutoff entry at a time, to guarantee round-trippable pipeline text.
- `IsRequested()` is a fast gate for whether command-line overrides were explicitly provided.
