# Research: sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVInstPrinter.h

Source group: `group-006578-f79d87ec7df7`
Grouped report: `Docs/researches/groups/group-006578-f79d87ec7df7_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVInstPrinter.h`
- Purpose: declares the SPIR-V MC instruction printer and its SPIR-V-specific helpers/state.
- Key symbols: `SPIRVInstPrinter` methods for operands, strings, decorations, extensions, variadic printing, and generated writer hooks.
- Dependencies/integration: derives from `MCInstPrinter`; caches extension-set IDs and integer bitwidth metadata between printed instructions.
- Risks/study notes: stateful printer means earlier instructions (`OpTypeInt`, `OpExtInstImport`) affect later formatting.
