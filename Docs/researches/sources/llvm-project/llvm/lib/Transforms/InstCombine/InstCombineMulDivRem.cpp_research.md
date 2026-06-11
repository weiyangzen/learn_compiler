# Research: sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineMulDivRem.cpp

Source group: `group-006658-e2e85f75c0b9`
Grouped report: `Docs/researches/groups/group-006658-e2e85f75c0b9_research.md`

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineMulDivRem.cpp`
- Purpose: implements InstCombine for integer/floating multiply, divide, and remainder, with many algebraic, bit-manipulation, intrinsic, and fast-math-driven rewrites.
- Important symbols and themes:
  - `visitMul`/`visitFMul` are large canonicalization hubs: power-of-two strength reduction, negation sinking via `Negator`, select/phi sinking, boolean-extension folds, `abs`, `pow/powi`, `sqrt`, `exp/exp2`, and vector/recurrence-specific patterns.
  - `commonIDivRemTransforms`, `commonIDivTransforms`, `commonIRemTransforms` centralize shared integer div/rem logic: non-zero divisor propagation, select-with-zero simplification, phi/select folding, demanded-bits, and multiply/shift factor cancellation.
  - `takeLog2` and `tryGetLog2` are recursive recognizers for exact power-of-two/log2 structure, enabling `mul -> shl` and `udiv -> lshr` style canonicalizations even through casts/selects/minmax.
  - `narrowUDivURem` sinks `zext` through unsigned div/rem to narrower types when lossless.
  - Floating-point helpers (`foldPowiReassoc`, `foldFMulReassoc`, `foldFDivConstantDivisor`, `foldFDivPowDivisor`, `foldFDivSqrtDivisor`) are guarded by FMF such as `reassoc`, `arcp`, `nnan`, `nsz`, `ninf`.
- Configuration and metadata:
  - Uses external `ProfcheckDisableMetadataFixes` when synthesizing selects from arithmetic.
  - Many transforms explicitly preserve/derive `nsw`, `nuw`, `exact`, fast-math flags, and sometimes intersect/union FMF across fused patterns.
- Dependencies: `PatternMatch` drives nearly all recognition; `InstructionSimplify`, `ValueTracking`, `KnownBits`, intrinsics (`pow`, `powi`, `sqrt`, `exp`, `abs`, `ldexp`, etc.), `BuildLibCalls` for libc `tan`, and shared InstCombine helpers from the internal header.
- Integration role: this file is the arithmetic optimizer for InstCombine. It translates expensive ops into cheaper ones (`mul`/`div` to shifts/selects/ands), exposes canonical IR for later passes, propagates no-wrap/exactness, and rewrites math idioms into intrinsics/library-friendly forms.
- Risks:
  - Integer rewrites are heavily conditioned on nowrap/exactness and non-zero assumptions; mistakes here would be miscompiles, especially around signed overflow and `INT_MIN / -1`.
  - Floating-point rewrites depend on precise FMF legality. Several comments note why `nnan`, `nsz`, `arcp`, `reassoc`, or `ninf` are required.
  - Some transforms intentionally increase uses and add `freeze` to control undef/poison, which is subtle but necessary.
  - Recursive `takeLog2` is depth-limited elsewhere; it recognizes only a curated safe subset of shapes.
- Study notes: the file is best read by category rather than function length: integer multiply, floating multiply, shared integer div/rem, `udiv`, `sdiv`, `urem`, `srem`, `fdiv`. Watch how pattern matching, poison handling, and flag propagation interact.
