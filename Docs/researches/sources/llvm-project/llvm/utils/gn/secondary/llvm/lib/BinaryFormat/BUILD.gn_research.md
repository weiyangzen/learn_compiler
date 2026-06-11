# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/BinaryFormat/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/BinaryFormat/BUILD.gn`
Purpose: packages object/binary format support into `LLVMBinaryFormat`. Key symbols: format-specific sources for COFF, ELF, Mach-O, Wasm, XCOFF, DXContainer, DWARF, SFrame, and MsgPack helpers. Dependencies: `Support`, `TargetParser`. Integration: shared low-level format enums/parsers used by Object, MC, DebugInfo, JITLink, ObjCopy, and tools. Risks/study: this is format taxonomy, not full object loading; keep boundary with `llvm/lib/Object` clear.
