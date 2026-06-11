# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXMachineFunctionInfo.h

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXMachineFunctionInfo.h`
Purpose: per-`MachineFunction` NVPTX metadata holder for image-handle symbol mappings.

Key symbols/configuration: `NVPTXMachineFunctionInfo`, `ImageHandleList`, `getImageHandleSymbolIndex`, `checkImageHandleSymbol`, custom `clone`.

Dependencies/integration: created by `NVPTXTargetMachine::createMachineFunctionInfo()` and consumed by image-handle replacement logic.

Risks: symbol lookup is linear over `SmallVector`, fine for small counts but intentionally simple. Stored data is only string names, not richer symbol objects.

Study notes: the state exists to make image-handle replacement stable across machine-code processing.
