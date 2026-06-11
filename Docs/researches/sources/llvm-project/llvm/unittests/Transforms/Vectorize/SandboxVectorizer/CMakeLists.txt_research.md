# Research: sources/llvm-project/llvm/unittests/Transforms/Vectorize/SandboxVectorizer/CMakeLists.txt

Source group: `group-007270-3fc14ead2d0d`
Grouped report: `Docs/researches/groups/group-007270-3fc14ead2d0d_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/SandboxVectorizer/CMakeLists.txt`
Purpose: build definition for `SandboxVectorizerTests`. Important configuration: same core/vectorize/parser components plus `SandboxIR`; test sources include dependency graph, legality, scheduler, seed collection, and utility tests. Integration role is the dedicated unit-test aggregation point for the sandbox vectorizer subsystem. Risk/study note: the explicit `SandboxIR` dependency highlights that these tests exercise the shadow IR layer, not only LLVM IR.
