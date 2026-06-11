# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/ExecutionEngine/MCJIT/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/ExecutionEngine/MCJIT/BUILD.gn`
Purpose: builds legacy `LLVMMCJIT`. Key symbols: single source `MCJIT.cpp`. Dependencies: `ExecutionEngine`, `RuntimeDyld`, `IR`, `Object`, `Support`, `Target`. Integration: legacy JIT path still used by `lli`. Risks/study: distinguish this older runtime-dyld-based stack from Orc/JITLink.
