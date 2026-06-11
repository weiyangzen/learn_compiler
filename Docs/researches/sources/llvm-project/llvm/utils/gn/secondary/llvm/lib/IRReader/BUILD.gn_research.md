# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/IRReader/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/IRReader/BUILD.gn`
Purpose: defines `LLVMIRReader`, which chooses between textual IR and bitcode loading. Key symbols: single `IRReader.cpp`. Dependencies: `AsmParser`, `Bitcode/Reader`, `IR`, `Support`. Integration: used by many tools needing generic LLVM module input. Risks/study: good boundary file for understanding LLVM input auto-detection.
