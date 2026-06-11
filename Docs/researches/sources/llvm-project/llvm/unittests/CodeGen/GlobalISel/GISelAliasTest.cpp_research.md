# Research: sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/GISelAliasTest.cpp

Source group: `group-007232-0bcfedf41c11`
Grouped report: `Docs/researches/groups/group-007232-0bcfedf41c11_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/GISelAliasTest.cpp`
- Purpose: tests `GISelAddressing::instMayAlias` on GlobalISel memory ops using simple pointer arithmetic and frame indexes.
- Key symbols: `SimpleAlias` covers identical addresses, volatile loads, atomic loads, and invariant-load-vs-store behavior; `OffsetAliasing` checks same-base/different-offset non-overlap vs overlap; `FrameIndexAliasing` distinguishes fixed vs non-fixed stack objects.
- Dependencies/integration/risks/study notes: depends on `MachineMemOperand`, `MachinePointerInfo`, frame info, and MMO flags. The frame-index test encodes a non-obvious rule: two different non-fixed FIs are treated as non-aliasing because final offsets are assigned later, while fixed objects may still alias relative to one another.
