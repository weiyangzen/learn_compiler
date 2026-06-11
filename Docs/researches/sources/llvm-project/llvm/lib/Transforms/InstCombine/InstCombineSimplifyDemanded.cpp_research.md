# Research: sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineSimplifyDemanded.cpp

Source group: `group-006661-24cc043f4c83`
Grouped report: `Docs/researches/groups/group-006661-24cc043f4c83_research.md`

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineSimplifyDemanded.cpp`
Purpose: general “only the demanded part matters” simplification engine for InstCombine. It simplifies integer instructions by demanded bits, vectors by demanded lanes, and floating-point ops by demanded FP classes, while also computing `KnownBits` / `KnownFPClass`.

Important symbols/configuration:
- `VerifyKnownBits` is a hidden debug option that cross-checks `SimplifyDemandedBits()` against `computeKnownBits()`.
- `SimplifyDemandedVectorEltsDepthLimit` bounds recursive vector-lane simplification.
- `ShrinkDemandedConstant()` is the basic “mask away unused constant bits” primitive.
- `SimplifyDemandedInstructionBits()` / `SimplifyDemandedBits()` / `SimplifyDemandedUseBits()` are the integer demanded-bits entry points.
- `SimplifyMultipleUseDemandedBits()` provides context-only simplification when the producer has multiple users.
- `simplifyShrShlDemandedBits()` and `simplifyShiftSelectingPackedElement()` are notable shift-aware demanded-bit helpers.
- `SimplifyDemandedVectorElts()` is the vector-lane counterpart, tracking poison lanes and simplifying shuffles/inserts/selects/bitcasts/masked loads.
- FP-class logic is handled by `SimplifyDemandedInstructionFPClass()`, `SimplifyDemandedUseFPClass()`, `SimplifyMultipleUseDemandedFPClass()`, plus many helpers such as `getFPClassConstant()`, `inferFastMathValueFlags()`, and `simplifyDemandedFPClass*` routines.

Dependencies:
- Uses `KnownBits`, `KnownFPClass`, `ValueTracking`, `PatternMatch`, `IntrinsicInst`, `ProfDataUtils`, `DataLayout`, `FastMathFlags`, `DenormalMode`, and InstCombine’s builder/replacement utilities.
- Relies on target hooks like `targetSimplifyDemandedUseBitsIntrinsic()` and vector/FPClass intrinsic hooks for target-specific behavior.
- Ties into debug-info salvage and poison/attribute dropping when rewrites weaken original guarantees.

Integration role:
- This file is shared infrastructure used throughout InstCombine; the shift combiner in the other file calls into it early (`SimplifyDemandedInstructionBits`) and later benefits from the known-bits facts it computes.
- It is both an analysis and rewrite layer: sometimes it mutates an instruction in place, sometimes replaces a use with a context-specific value, and sometimes only computes known information for downstream combines.
- The split between single-use and multiple-use paths is central to its design.

Risks:
- Many rewrites must drop flags/metadata after simplification: `nuw`/`nsw`, `exact`, disjointness, fast-math flags, and UB-implying attrs are all actively managed.
- Pointer results are treated specially because provenance prevents naive constant replacement; `ptrmask` handling is deliberately conservative.
- Vector poison vs. undef semantics are subtle here; comments explicitly call out places where poison propagation is approximate or intentionally conservative.
- Depth limits and one-use checks are part of the correctness/performance model; removing them would risk compile-time blowups or non-profitable duplication.

Study notes:
- For integer reasoning, start at `SimplifyDemandedUseBits()`; it is the main opcode switch.
- For vector behavior, `SimplifyDemandedVectorElts()` shows how lane demand and poison tracking interact.
- For FP, the key pattern is: adjust demanded mask from FMF, recursively simplify operands, compute `KnownFPClass`, then possibly fold to constants or infer stronger FMF.
