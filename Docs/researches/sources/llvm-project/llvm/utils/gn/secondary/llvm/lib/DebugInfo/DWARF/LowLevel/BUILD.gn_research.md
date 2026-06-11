# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/DebugInfo/DWARF/LowLevel/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/DebugInfo/DWARF/LowLevel/BUILD.gn`
Purpose: defines `LLVMDebugInfoDWARFLowLevel` for reusable DWARF expression/CFI primitives. Key symbols: `DWARFCFIProgram.cpp`, `DWARFExpression.cpp`, `DWARFUnwindTable.cpp`. Dependencies: `BinaryFormat`, `Support`, `TargetParser`. Integration: lower layer under full DWARF and CFI checker libraries. Risks/study: separation from full DWARF reader is intentional; use this for encoding/decoding mechanics.
