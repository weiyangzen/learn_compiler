# Research: sources/llvm-project/llvm/lib/Transforms/Utils/GlobalStatus.cpp

Source group: `group-006689-a5f6712949f7`
Grouped report: `Docs/researches/groups/group-006689-a5f6712949f7_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/GlobalStatus.cpp`
- Purpose: computes usage/status facts about a global-like value and decides whether constants are safely discardable.
- Important symbols: `strongerOrdering`, `isSafeToDestroyConstant`, recursive `analyzeGlobalAux`, and `GlobalStatus::analyzeGlobal`.
- Dependencies: IR `Use` graph traversal, `GlobalVariable`, load/store/atomic orderings, memory intrinsics, PHI/select/GEP/address-space-cast traversal, and thread-local intrinsic handling.
- Integration role: supports transforms that need to know whether a global is loaded, stored once, compared, accessed by multiple functions, or involved in ordering-sensitive operations.
- Risks/limits: analysis is conservative and bails on volatile ops, unknown instructions, non-callee call uses, unsafe constant users, thread-dependent stored constants, and address escapes. Recursive user traversal needs `VisitedUsers` to avoid PHI/select explosions.
- Study notes: `StoredType` is refined from initializer-equivalent stores through `StoredOnce` up to generic `Stored`; loads/stores strengthen `AtomicOrdering`; constant-expression pointers are recursively followed only when pointer-typed.
