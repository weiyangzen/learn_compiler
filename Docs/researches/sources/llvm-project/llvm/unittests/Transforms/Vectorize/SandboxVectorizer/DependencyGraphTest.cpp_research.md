# Research: sources/llvm-project/llvm/unittests/Transforms/Vectorize/SandboxVectorizer/DependencyGraphTest.cpp

Source group: `group-007270-3fc14ead2d0d`
Grouped report: `Docs/researches/groups/group-007270-3fc14ead2d0d_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/SandboxVectorizer/DependencyGraphTest.cpp`
Purpose: comprehensive tests for `SandboxVectorizer`’s `DependencyGraph` and `MemDGNode` behavior over use-def edges, memory aliasing, stack save/restore, interval extension, and live graph updates after create/erase/move/setOperand/RAUW operations. Important symbols include `DGNode::isMemDepCandidate`, `isMemIntrinsic`, `isStackSaveOrRestoreIntrinsic`, `DependencyGraph::extend`, `MemDGNode` predecessor/successor APIs, interval builders, and unscheduled-successor accounting. Dependencies are substantial: SandboxIR wrappers, alias analysis (`BasicAAResult`, `AAResults`), dominance, TLI, and intrusive callbacks from IR mutation. Integration role is central scheduling infrastructure for the sandbox vectorizer; it must maintain correct dependency edges as the IR mutates. Risks/study notes: many tests assert internal counters and chain topology, so this file documents not just semantic dependencies but the graph’s incremental-update invariants.
