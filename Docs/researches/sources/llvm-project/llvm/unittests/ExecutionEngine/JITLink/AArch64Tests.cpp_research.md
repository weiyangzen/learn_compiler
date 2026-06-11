# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/AArch64Tests.cpp

Source group: `group-007241-7c11835fea5d`
Grouped report: `Docs/researches/groups/group-007241-7c11835fea5d_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/AArch64Tests.cpp`
- **Purpose:** Smoke-tests AArch64 `LinkGraph` construction and GOT/PLT table-manager deduplication.
- **Important symbols/configuration:** `EmptyLinkGraph` checks triple/pointer size/endianness and empty symbol/block collections; `GOTAndStubs` creates an external symbol, requests PLT entries twice via fresh managers, and verifies sections/entries are reused rather than duplicated.
- **Dependencies:** `aarch64.h`, `LinkGraph`, ORC symbol pool, table managers, GoogleTest.
- **Integration role:** Protects lazy creation and caching behavior of AArch64 GOT/PLT support within a graph.
- **Risks:** Structural only; does not validate machine code contents of stubs.
- **Study notes:** Mirrors x86_64 coverage and shows table-manager lifecycle independence from persistent graph state.
