# Research: sources/llvm-project/llvm/unittests/ADT/MapVectorTest.cpp

Source group: `group-007223-631ab1ac3b8f`
Grouped report: `Docs/researches/groups/group-007223-631ab1ac3b8f_research.md`

## `sources/llvm-project/llvm/unittests/ADT/MapVectorTest.cpp`
- Purpose: covers ordered-map semantics for `MapVector` and `SmallMapVector`: insertion stability, erase/pop behavior, emplacement/assignment APIs, iteration order, key/value views, and support for move-only mapped types.
- Important symbols/config: custom key type `A` with `DenseMapInfo<A>`, copy/move tracker `CountCopyAndMove`, `try_emplace`, `insert_or_assign`, `getArrayRef`, `keys()`, `values()`, plus tests for both small-buffer and spilled `SmallMapVector` configurations.
- Dependencies/integration: depends on `MapVector.h`, `ArrayRef.h`, `iterator_range.h`, gtest, and gmock; the custom `DenseMapInfo` specialization shows how user-defined keys integrate with the underlying dense map.
- Risks/study notes: these tests emphasize that insertion order is preserved separately from key lookup storage, and that duplicate-key operations must not mutate order unexpectedly; the copy/move accounting is especially useful when auditing perfect-forwarding or avoiding accidental moves of keys and values.
