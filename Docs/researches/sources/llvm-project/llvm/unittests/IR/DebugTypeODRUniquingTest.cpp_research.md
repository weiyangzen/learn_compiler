# Research: sources/llvm-project/llvm/unittests/IR/DebugTypeODRUniquingTest.cpp

Source group: `group-007247-b02021be6070`
Grouped report: `Docs/researches/groups/group-007247-b02021be6070_research.md`

## `sources/llvm-project/llvm/unittests/IR/DebugTypeODRUniquingTest.cpp`
Purpose: validates LLVMContext-controlled ODR uniquing for debug composite types and update semantics for forward declarations versus definitions.

Important symbols/configuration: `LLVMContext::enableDebugTypeODRUniquing/disableDebugTypeODRUniquing/isODRUniquingDebugTypes`; `DICompositeType::getODRType`, `getODRTypeIfExists`, `buildODRType`; `DINode::FlagFwdDecl`; UUIDs modeled as `MDString`.

Dependencies: `llvm/BinaryFormat/Dwarf.h`, `DebugInfoMetadata`, `LLVMContext`, gtest. No IR parsing; tests operate directly on metadata nodes.

Integration role: covers the metadata uniquing cache that frontends/debug type builders rely on to merge equivalent ODR types across declarations/definitions.

Risks: semantics are intentionally asymmetric. `getODRType` returns cached type regardless of changed non-key fields, while `buildODRType` only promotes a forward decl to a definition once and ignores later incompatible updates. Consumers must not expect structural re-merging after initial definition.

Study notes: `buildODRTypeFields` is the best compact reference for which fields may be populated during promotion. The tests show identifier is the stable key; flags and most payload fields are mutable only during the forward-decl-to-definition transition.
