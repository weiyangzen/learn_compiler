# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXLowerAlloca.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXLowerAlloca.cpp`
Purpose: rewrites `alloca` usage so stack objects are made visible as local-address-space memory, enabling `.local` PTX accesses after later address-space inference.

Key symbols/configuration: `NVPTXLowerAlloca`, `ADDRESS_SPACE_GENERIC`, `ADDRESS_SPACE_LOCAL`, inserted `AddrSpaceCastInst` pair, `createNVPTXLowerAllocaPass()`.

Dependencies/integration: depends on NVPTX address-space constants from `NVPTXBaseInfo.h`; relies on later `InferAddressSpaces` to fold the generic/local cast pattern. Scheduled in address-space inference flow from `NVPTXTargetMachine.cpp`.

Risks: intentionally updates only non-volatile `load`/`store` plus `GEP` and `bitcast` users; other uses remain untouched, which avoids bad casts but can leave less optimized IR. Assumes allocas only live in generic/local AS.

Study notes: this pass is about exposing target intent to later IR optimization, not directly changing memory semantics.
