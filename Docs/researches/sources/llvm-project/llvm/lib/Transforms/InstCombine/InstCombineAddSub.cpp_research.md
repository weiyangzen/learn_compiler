# Research: sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineAddSub.cpp

Source group: `group-006654-46c11ddff514`
Grouped report: `Docs/researches/groups/group-006654-46c11ddff514_research.md`

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineAddSub.cpp`
Purpose: implements InstCombine folds for scalar `add`/`sub`/`fadd`/`fsub`/`fneg`, combining algebraic simplification, canonicalization, flag inference (`nuw`/`nsw`, FMF), pointer-difference folding, and a small unsafe-FP reassociation engine.

Important symbols/configuration:
- `FAddendCoef`, `FAddend`, `FAddCombine`: local helpers for unsafe FP reassociation when `reassoc` and `nsz` are present. They model an FP expression as symbolic addends with small integer or `APFloat` coefficients, merge like terms, enforce an instruction quota, and rebuild an equivalent shorter expression.
- `InstCombinerImpl::visitAdd`, `visitSub`, `visitFAdd`, `visitFSub`, `visitFNeg`: main entry points; each first asks generic simplifiers (`simplify*Inst`, associative/commutative simplifiers, select/phi folds) before applying many hand-written pattern folds.
- Integer helpers such as `foldAddWithConstant`, `foldNoWrapAdd`, `SimplifyAddWithRemainder`, `foldDivCeil`, `foldAddToAshr`, `foldBoxMultiply`, `foldSquareSumInt`, `foldSubOfMinMax`, `OptimizePointerDifference`.
- FP helpers such as `factorizeLerp`, `factorizeFAddFSub`, `foldSquareSumFP`, `foldFNegIntoConstant`, `hoistFNegAboveFMulFDiv`.
- `CommonPointerBase`: discovers a shared GEP base between two pointers so `ptrtoint(lhs) - ptrtoint(rhs)` can become scaled GEP-offset arithmetic.

Dependencies:
- Heavy use of `PatternMatch` combinators (`m_Add`, `m_Sub`, `m_FNeg`, `m_UMin`, `m_Intrinsic`, etc.) to encode canonical IR patterns.
- Uses `InstructionSimplify`, `ValueTracking`, `KnownBits`, `ConstantRange`, `APInt`, `APFloat`, and `DataLayout` to prove non-overflow, mask properties, sign-bit behavior, and pointer offset legality.
- Rebuilds IR through `InstCombiner::BuilderTy`, usually preserving debug locations, fast-math flags, and sometimes wrap flags explicitly.

Integration role:
- This is one of InstCombine’s core arithmetic canonicalization units. It turns many semantically equivalent forms into preferred IR shapes that later analyses/codegen understand better: e.g. `X+X -> shl`, bitwise/add/sub identities, min/max-to-saturating intrinsic conversions, reduction canonicalization, and same-base pointer subtraction into element counts.
- It also opportunistically strengthens flags (`nuw`/`nsw`) when proofs succeed, then requeues recurrence users, which can unlock later scalar evolution and loop optimizations.
- FP transforms are intentionally gated by FMF (`reassoc`, `nsz`, sometimes `ninf`/`nnan`) and one-use checks to balance legality and profitability.

Risks:
- Several folds rely on subtle poison/undef, one-use, and no-wrap conditions; mistakes here would silently miscompile. This file is particularly sensitive around `nuw`/`nsw` propagation, `computeKnownBits`, and transforms that replace `add/sub` with bitwise ops or saturating intrinsics.
- FP legality is delicate: many transforms require ignoring signed zero; some comments call out denormal/FTZ caveats and special handling for `ninf`/`nsz`.
- `FAddendCoef` uses manual in-place `APFloat` lifetime management via `AlignedCharArrayUnion`; correctness depends on `IsFp`/`BufHasFpVal` state consistency.
- Profitability heuristics are local and ad hoc (`hasOneUse`, instruction quotas, “avoid growth” guards), so behavior may be brittle if surrounding canonical forms change.

Study notes:
- Read `visitAdd`/`visitSub` as a catalog of IR idioms: they are pattern-driven and ordered so earlier canonicalizations enable later ones.
- `FAddCombine` is the most self-contained subsystem here: follow `drillValueDownOneStep` -> `simplifyFAdd` -> `createNaryFAdd`.
- Pointer-difference optimization is a separate mini-pipeline: `CommonPointerBase::compute` + `isExpensive` + `OptimizePointerDifference`.
- Many helpers note “keep in sync” requirements (`calcInstrNumber` vs `createAddendVal`), which are maintenance hotspots.
