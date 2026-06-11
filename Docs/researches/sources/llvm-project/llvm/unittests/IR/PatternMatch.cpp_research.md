# Research: sources/llvm-project/llvm/unittests/IR/PatternMatch.cpp

Source group: `group-007250-a2196c622774`
Grouped report: `Docs/researches/groups/group-007250-a2196c622774_research.md`

## `sources/llvm-project/llvm/unittests/IR/PatternMatch.cpp`
Purpose: comprehensive unit coverage for `llvm::PatternMatch`, spanning scalar/vector constants, arithmetic/logical/intrinsic matchers, poison/undef handling, min/max idioms, IR structural patterns, and mutable/const matcher overloads.

Important symbols/configuration:
- `PatternMatchTest` creates an in-memory module/function/basic block with `IRBuilder<NoFolder>` so instructions are never constant-folded away.
- Tests cover many matcher families: `m_OneUse`, `m_SpecificInt_ICMP`, sign predicates, `m_Unless`, `m_BitwiseLogic`, `m_c_XorLike`, cast/conversion matchers, `m_SelectLike`, bitcast variants, `m_CheckedInt`, power-of-two matchers, floating min/max idioms, overflowing binop matchers, load/store/vector ops, undef/poison-sensitive constant matchers, `m_FNeg`, branch matchers, overflow intrinsic extraction, generic intrinsic matchers, predicate-typed constant matchers, `m_PtrAdd`, shift-or-self, and commutative deferred intrinsic matching.
- Typed tests (`MutableConstTest`) verify the same matcher APIs operate on mutable and const `Value`/`Instruction` pointers.

Dependencies:
- Uses broad IR surface: `PatternMatch.h`, `IRBuilder`, `Instructions`, `Operator`, constants/types, `Intrinsic`, `MDBuilder`, `ValueTracking`.
- Heavy reliance on exact IR construction semantics, especially vector splats, poison/undef mixtures, and no-folder builder behavior.

Integration role:
- Serves as the main executable spec for pattern-matcher semantics used by many optimizations and canonicalization passes.
- Particularly important for poison-vs-undef policy, commutative matching, and recognition of select-based min/max or logical idioms.

Risks:
- Very broad file; matcher behavior changes can cause many unrelated-looking failures.
- Some tests encode nuanced poison allowances (`m_APIntAllowPoison`, `m_NotForbidPoison`, `m_CheckedFp`) that are easy to regress when simplifying matcher internals.
- Uses exact idiom shapes, so alternative but equivalent IR forms are intentionally not covered.

Study notes:
- `NoFolder` is central: these tests want raw IR nodes, not folded constants.
- The floating-point min/max sections are useful for understanding ordered vs unordered select idiom recognition.
- The poison/undef vector sections document subtle matcher contracts better than prose docs usually do.
