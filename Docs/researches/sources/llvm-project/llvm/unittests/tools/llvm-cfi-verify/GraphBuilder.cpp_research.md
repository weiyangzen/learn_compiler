# Research: sources/llvm-project/llvm/unittests/tools/llvm-cfi-verify/GraphBuilder.cpp

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-cfi-verify/GraphBuilder.cpp`
- Verifies `GraphBuilder::buildFlowGraph` output structure rather than raw disassembly semantics, including branch-node paths, orphan detection, loop handling, and reuse of intermediate work.
- Important helpers are `HexStringifyContainer`, `PrintTo` overloads for `ConditionalBranchNode`/`GraphResult`, and matcher `HasPath`, which together make graph-path assertions readable.
- Integration role: this is the contract for reverse control-flow graph recovery used by CFI validation. Risks are tight coupling to path-flattening details and target-specific x86 decoding; failures here likely indicate semantic regressions rather than formatting issues.
