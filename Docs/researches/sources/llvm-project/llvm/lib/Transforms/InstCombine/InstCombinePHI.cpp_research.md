# Research: sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombinePHI.cpp

Source group: `group-006659-51e1b6aa7b18`
Grouped report: `Docs/researches/groups/group-006659-51e1b6aa7b18_research.md`

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombinePHI.cpp`

Implements `InstCombinerImpl::visitPHINode()` and its PHI-specific canonicalization/folding helpers for LLVM InstCombine. The file rewrites PHIs into cheaper or more canonical SSA shapes, removes dead/cyclic PHI webs, CSEs identical PHIs, and recognizes control-flow/induction-variable patterns. It is optimization logic only; it mutates IR while preserving semantics and relies heavily on dominance, insertion-point legality, and one-use checks to avoid regressions.

Important symbols and configuration:
- `MaxNumPhis` (`instcombine-max-num-phis`): compile-time guard for pointer/int PHI matching work in `foldIntegerTypedPHI()`.
- Statistics: `NumPHIsOfInsertValues`, `NumPHIsOfExtractValues`, `NumPHICSEs`.
- `PHIArgMergedDebugLoc()`: merges operand debug locations onto synthesized replacement instructions.
- Structural folds:
  - `foldDeadPhiWeb()`: removes PHI-only use webs by replacing with poison, capped at 16 visited PHIs.
  - `foldIntegerTypedPHI()`: replaces `int` PHI + `inttoptr` with pointer PHI when pointer provenance can be reconstructed or synthesized.
  - `foldPHIArgIntToPtrToPHI()`: strips round-trip `inttoptr(ptrtoint(x))` on PHI operands when all PHI users are `ptrtoint`.
  - `foldPHIArg{InsertValue,ExtractValue,BinOp,GEP,Load,Zexts,Op}IntoPHI()`: hoist common operations through the PHI when all incoming instructions match strict shape/use constraints.
  - `SliceUpIllegalIntegerPHI()`: decomposes oversized/illegal integer PHIs into truncated extracted slices used by `trunc` or `lshr+trunc`.
  - `simplifyUsingControlFlow()`: replaces constant-input PHIs with dominating branch/switch conditions when edge dominance proves equivalence.
  - `foldDependentIVs()`: folds dependent induction-variable recurrences into direct expressions over the base IV.
- Helper records:
  - `PHIUsageRecord`, `LoweredPHIRecord`, and `DenseMapInfo<LoweredPHIRecord>` support illegal-integer PHI slicing memoization.

Dependencies and visible contracts:
- Uses InstCombine internals via `InstCombineInternal.h`, `InstCombiner.h`, `replaceInstUsesWith()`, `eraseInstFromFunction()`, `InsertNewInstBefore()`, `Builder`, `DL`, `DT`, and `SQ`.
- Relies on LLVM analyses/utilities: `InstructionSimplify`, `ValueTracking` (`isKnownNonZero`, `matchSimpleRecurrence`), `PatternMatch`, `Local.h`, dominance queries, metadata/TBAA combining, debug-location merging.
- Type/layout sensitivity is explicit: pointer-size equality, legal integer width checks, address spaces, alloca/GEP heuristics, EHPad/no-insertion-point restrictions, invoke/critical-edge restrictions.

Integration role in InstCombine:
- `visitPHINode()` is a staged dispatcher. It first tries generic simplification, then specialized PHI folds, then dead/use-based cleanups, then canonical ordering/CSE, then illegal-integer/control-flow/IV-specific rewrites.
- The ordering matters: early one-use and opcode-shape checks unlock local simplifications before broader canonicalization; later canonicalization (`PredOrder`, identical-PHI CSE) improves downstream pass effectiveness rather than correctness.
- The file bridges several LLVM subsystems: CFG dominance facts, SSA canonicalization, scalar evolution-like recurrence matching, debug info, and metadata preservation.

Risks and correctness constraints visible here:
- Several transforms intentionally bail out on profitability or legality grounds: too many PHIs, multiple varying operands, atomic/non-simple loads, EH pads, missing insertion points, terminators, invokes on critical edges, illegal cast widening, constant-index GEP pessimization, static alloca sinking concerns.
- Many rewrites depend on `hasOneUse()` to avoid code growth or duplication; removing those guards would likely regress register pressure or compile time.
- Poison semantics matter: dead/cyclic PHIs are replaced with `PoisonValue`, and `dropPoisonGeneratingFlags()` is used when nonzero-replacement could invalidate `or disjoint` assumptions.
- There is one notable subtlety in `SliceUpIllegalIntegerPHI()`: it mutates predecessor blocks by inserting `lshr`/`trunc` before terminators, so dominance/insertion-point assumptions are critical.

Study notes:
- Read `visitPHINode()` as the control map; most helpers are self-contained pattern recognizers.
- The main recurring design pattern is: prove all incoming values are the same operation shape, build replacement PHIs for the varying operands only, then rebuild one merged operation after the PHI.
- Profitability is mostly heuristic and local, not cost-model-driven.
- Good test targets from this file alone would include: PHI-of-load/load sinking legality, pointer/int PHI reconstruction, identical PHI CSE after predecessor reordering, illegal wide-integer slicing, and branch/switch-derived constant PHI elimination.
