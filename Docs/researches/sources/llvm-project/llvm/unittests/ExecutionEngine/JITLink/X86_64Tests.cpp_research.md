# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/X86_64Tests.cpp

Source group: `group-007241-7c11835fea5d`
Grouped report: `Docs/researches/groups/group-007241-7c11835fea5d_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/X86_64Tests.cpp`
- **Purpose:** Smoke-tests x86_64 `LinkGraph` construction and GOT/PLT table-manager reuse.
- **Important symbols/configuration:** Same structure as `AArch64Tests.cpp`: validates target properties on an empty graph, then verifies that requesting a PLT entry for the same external symbol does not duplicate GOT/PLT sections or entries across manager instances.
- **Dependencies:** `x86_64.h`, `LinkGraph`, ORC symbol pool, GoogleTest.
- **Integration role:** Protects x86_64-specific table manager caching behavior.
- **Risks:** Structural only; does not inspect stub instructions or relocation contents.
- **Study notes:** Pair with the AArch64 version to see the shared table-manager pattern across backends.
