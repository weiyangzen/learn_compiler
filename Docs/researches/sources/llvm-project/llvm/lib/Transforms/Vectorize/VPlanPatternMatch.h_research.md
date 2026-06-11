# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanPatternMatch.h

Source group: `group-006701-5857a15ce9dc`
Grouped report: `Docs/researches/groups/group-006701-5857a15ce9dc_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanPatternMatch.h`
- Purpose: provides a VPlan-native pattern-matching DSL, modeled after LLVM IR matchers, for recognizing VP recipes/values during VPlan transforms.
- Important symbols:
  - Generic entry points: `match(...)`, `match_fn(...)`.
  - Value matchers: `m_VPValue`, `m_VPIRValue`, `m_Specific`, `m_Deferred`, constant matchers (`m_SpecificInt`, `m_ZeroInt`, `m_One`, `m_False`, `m_True`, `m_APInt`, `m_ConstantInt`, `m_Poison`).
  - Recipe/operator matchers are built from `Recipe_match` and friends, covering VP instructions plus widening/replication forms for arithmetic, casts, compares, selects, GEPs, branch ops, reductions, extracts, logical ops, intrinsics, loads/stores, derived IVs, etc.
  - Specialized helpers include `matchFindIVResult`, `m_CanonicalIV`, `m_MaskedLoad`, `m_MaskedStore`, `m_Intrinsic`, `m_OneUse`, and GEP binding helpers.
- Dependencies: `VPlan.h` plus `llvm/Support/PatternMatchHelpers.h`; it also assumes many concrete VP recipe classes and opcodes.
- Integration role: this is the recognition layer used heavily by VPlan transforms. In the provided subset, `VPlanConstruction.cpp` and `VPlanPredicator.cpp` rely on it to identify recurrence, reduction, branch, extract, select, and IV patterns succinctly.
- Risks:
  - Many matchers intentionally accept multiple recipe classes with similar semantics; this is powerful but can hide mismatches if a new recipe class is introduced and not covered.
  - Some matchers accept masked instructions by ignoring the trailing mask operand only in specific cases; callers need to know which abstractions are mask-aware.
  - `m_Specific` vs `m_Deferred` is a subtle footgun when the same match expression binds and reuses a value.
- Study notes: `Recipe_match` is the core abstraction. Once that template is clear, most helpers are thin aliases encoding canonical VPlan idioms. The file is best read as a vocabulary reference for transform code.
