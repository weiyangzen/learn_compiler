# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/Inputs/has-exdllcharacteristics.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/Inputs/has-exdllcharacteristics.yaml`
COFF YAML image with a populated debug directory and normal `DLLCharacteristics`. Purpose is to test reporting of extended DLL/debug characteristics from a realistic PE optional header plus `.rdata` debug payload. Key fields are `Machine: AMD64`, `IMAGE_FILE_DLL`, the debug RVA/size, and the RSDS-style blob in section data; risk is that most payload bytes are opaque but structurally important.
