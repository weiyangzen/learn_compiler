# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTargetObjectFile.h

Source group: `group-006585-93e6c6d16243`
Grouped report: `Docs/researches/groups/group-006585-93e6c6d16243_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTargetObjectFile.h`
Purpose: SPIR-V-specific object-file lowering policy. It forces constants and globals into a single section.

Important symbols/configuration: all three overrides (`getSectionForConstant`, `getExplicitSectionGlobal`, `SelectSectionForGlobal`) return `TextSection`. The comment explains the rationale: except for the 5-word SPIR-V header, the module is a linear instruction stream in a required order.

Dependencies/integration role: this adapts LLVM’s object-file abstraction to SPIR-V’s module layout model, where “data” is emitted as instructions rather than into ELF/COFF-style segmented sections.

Risks/study notes: section-kind distinctions are intentionally discarded. That is correct for SPIR-V’s serialized module model, but it means any feature expecting differentiated constant/data sections must be implemented at a different layer.
