# Research: sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineShifts.cpp

Source group: `group-006661-24cc043f4c83`
Grouped report: `Docs/researches/groups/group-006661-24cc043f4c83_research.md`

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineShifts.cpp`
Purpose: shift-focused InstCombine logic for `shl`, `lshr`, and `ashr`. This file is the shift canonicalization and legality layer: it rewrites nested shifts, pushes shifts through other ops, removes redundant masks, infers flags, and recognizes “shifted sign/zero-bit extraction” idioms.

Important symbols/configuration:
- `canTryToConstantAddTwoShiftAmounts()` guards reassociation when shift amounts may have been looked through `zext`; it prevents bogus “sum < bitwidth” reasoning after narrowing.
- `reassociateShiftAmtsOfTwoSameDirectionShifts()` folds `(x << Q) << K`, `(x >> Q) >> K`, and selected trunc/right-shift patterns; also has an analysis-only path for sign-bit extraction.
- `dropRedundantMaskingOfLeftShiftInput()` removes or rebuilds masks before `shl` when the post-shift live bits make the original mask redundant.
- `foldShiftOfShiftedBinOp()`, `commonShiftTransforms()`, `FoldShiftByConstant()` are the main generic shift-combine entry points.
- `canEvaluateShifted()`, `canEvaluateShiftedShift()`, `getShiftedValue()`, `foldShiftedShift()` propagate constant shifts into expressions to shorten dependency chains.
- `foldLShrOverflowBit()` recognizes `lshr` of widened adds and rewrites to overflow tests.
- `setShiftFlags()` infers `nuw`/`nsw`/`exact` from `KnownBits`.
- Visitors `visitShl()`, `visitLShr()`, `visitAShr()` layer opcode-specific combines on top of the shared helpers.
- `foldVariableSignZeroExtensionOfVariableHighBitExtract()` recognizes variable-width sign/zero extension around extracted high bits.

Dependencies:
- Heavy use of `PatternMatch` matchers, `SimplifyQuery`, `simplifyAddInst`/`simplifySubInst`, `ConstantFold*`, `computeKnownBits`, `ComputeNumSignBits`, `MaskedValueIsZero`, `CmpIntrinsic`, and IR builders.
- Depends on InstCombine infrastructure for one-use checks, worklist behavior, replacement helpers, and flag propagation.
- Uses LLVM intrinsics opportunistically (`ctlz`, `cttz`, `ctpop`, `bswap`) to collapse shifts into compares or narrower ops.

Integration role:
- This is the shift-specific implementation behind InstCombine’s `visitShl/LShr/AShr`.
- It also consumes demanded-bits reasoning via `SimplifyDemandedInstructionBits()` and feeds later combines by producing more canonical masks, compares, and narrowed operations.
- Many transforms are explicitly profitability-aware: they require one-use, avoid breaking canonical `not` forms, and preserve flags only when provably safe.

Risks:
- Correctness is tightly coupled to poison/UB rules for shifts: almost every fold checks shift amounts against bitwidth or drops flags when that proof is weakened.
- Truncation between shifts is a recurring hazard; the code handles it conservatively and often requires one-use to avoid introducing extra live instructions.
- Several transforms are exact-flag / wrap-flag sensitive; losing or over-preserving `exact`, `nuw`, or `nsw` would change semantics.
- `undef` handling is nontrivial in mask rebuilding; this file deliberately replaces some `undef` shift counts with sentinel constants to preserve undefinedness through re-created shifts.

Study notes:
- Read `commonShiftTransforms()` first; it is the dispatch hub.
- Then study `visitShl`, `visitLShr`, `visitAShr` as opcode-specific rule catalogs.
- The most legality-sensitive helpers are `reassociateShiftAmtsOfTwoSameDirectionShifts()`, `dropRedundantMaskingOfLeftShiftInput()`, and `canEvaluateShifted()`.
