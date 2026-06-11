# Research: sources/llvm-project/llvm/utils/TableGen/Basic/SDNodeProperties.h

Source group: `group-007274-58ff72d48b92`
Grouped report: `Docs/researches/groups/group-007274-58ff72d48b92_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Basic/SDNodeProperties.h`
- Purpose: defines the `SDNP` bit positions and parser declaration for SelectionDAG node properties.
- Important symbols: `enum SDNP` and `parseSDPatternOperatorProperties`.
- Dependencies/integration/risk/study notes: correctness depends on synchronization with the string cases in `SDNodeProperties.cpp`; emitted/consuming code assumes these enum ordinals are stable bit indices.
