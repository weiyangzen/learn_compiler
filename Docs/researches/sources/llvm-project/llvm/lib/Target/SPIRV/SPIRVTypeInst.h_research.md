# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTypeInst.h

Source group: `group-006585-93e6c6d16243`
Grouped report: `Docs/researches/groups/group-006585-93e6c6d16243_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTypeInst.h`
Purpose: header for a lightweight, hashable handle to SPIR-V type-defining `MachineInstr`s.

Important symbols/configuration: it supports pointer-like access, boolean/null checks, equality by wrapped pointer, and helpers `isTypeIntN`, `isAnyTypeFloat`, `isTypeIntOrFloat`. `UncheckedConstructor` exists solely so `DenseMapInfo<SPIRVTypeInst>` can fabricate empty/tombstone keys without tripping the constructor assertion.

Dependencies/integration role: this type is designed to move through maps/sets and utility APIs without repeatedly revalidating the underlying MIR instruction. It is part of the type-tracking interface shared with `SPIRVGlobalRegistry` and helper code.

Risks/study notes: default/null construction is allowed, so callers must not dereference before checking truthiness. The comments explicitly note the DenseMap sentinel bypass; that invariant matters if this wrapper is extended.
