# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/CMakeLists.txt

Source group: `group-007241-7c11835fea5d`
Grouped report: `Docs/researches/groups/group-007241-7c11835fea5d_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/CMakeLists.txt`
- **Purpose:** Declares `JITLinkTests` and its source set.
- **Important symbols/configuration:** Links all built targets plus `JITLink`, `Object`, `OrcShared`, `Support`, and `TargetParser`; adds a wide source list spanning architecture backends, link-graph utilities, EH frame handling, memory manager errors, and stubs; links `LLVMTestingSupport`.
- **Dependencies:** Broad JITLink and target stack.
- **Integration role:** Central build manifest for the JITLink unittest suite.
- **Risks:** Because it links `${LLVM_TARGETS_TO_BUILD}`, suite availability and coverage depend on configured backends.
- **Study notes:** Good index of the JITLink test surface.
