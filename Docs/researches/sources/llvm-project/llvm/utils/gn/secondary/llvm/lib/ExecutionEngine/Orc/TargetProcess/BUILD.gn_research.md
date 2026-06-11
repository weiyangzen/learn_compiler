# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/ExecutionEngine/Orc/TargetProcess/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/ExecutionEngine/Orc/TargetProcess/BUILD.gn`
Purpose: builds `LLVMOrcTargetProcess`, the in-target/executor-side support library. Key symbols: bootstrap values, resolvers, shared memory mapper service, JITLoader integrations, dylib/memory managers, remote EPC server, EH/unwind helpers. Dependencies: `Orc/Shared`, `Support`, `TargetParser`; links `rt` on Linux. Integration: paired with Orc host-side control for out-of-process/in-process execution. Risks/study: boundary protocol and platform-specific loader interactions are central.
