# Research: sources/llvm-project/llvm/unittests/Transforms/Utils/FunctionComparatorTest.cpp

Source group: `group-007269-148a05bbbe6b`
Grouped report: `Docs/researches/groups/group-007269-148a05bbbe6b_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Utils/FunctionComparatorTest.cpp`

- Purpose: sanity-checks `FunctionComparator` protected API exposure and basic comparison semantics through a trivial derived test harness.
- Important symbols:
  - `TestFunction`: builds a one-block `i8 (ptr)` function that loads, adds a constant, and returns.
  - `TestComparator`: derived wrapper exposing `compare`, `compareSignature`, `cmpBasicBlocks`, `cmpConstants`, `cmpGlobalValues`, `cmpValues`, `cmpOperations`, `cmpTypes`, and primitive comparators.
  - `GlobalNumberState`.
- Dependencies/configuration: uses IRBuilder-based function synthesis instead of textual IR.
- Integration role: confirms the comparator’s protected helpers are callable from subclasses and that their coarse ordering behavior is stable on a simple unequal-constant case.
- Risks:
  - this is shallow API coverage; it does not explore structural-function equivalence beyond a single block;
  - ordering results like `-1` are exact and may be sensitive to comparator policy changes.
- Study notes: useful mainly as an API/derivation reference rather than as semantic coverage of function merging or structural hashing.
