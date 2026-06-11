# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/MC/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/MC/BUILD.gn`
Purpose: builds `LLVMMC`, LLVM’s machine-code abstraction/emission library. Key symbols/config: public dep on `llvm-config`; deps on BinaryFormat, CodeView, DWARF low-level, Support, TargetParser; sources cover asm info/streamers, assembler, object writers for many formats, DWARF/CodeView helpers, target registry, SPIR-V/DXContainer, sections/symbols. Integration: core substrate for assemblers, disassemblers, backends, and object emission. Risks/study: MC is a major architectural seam; start with `MCContext`, `MCStreamer`, `MCAssembler`, and target registry.
