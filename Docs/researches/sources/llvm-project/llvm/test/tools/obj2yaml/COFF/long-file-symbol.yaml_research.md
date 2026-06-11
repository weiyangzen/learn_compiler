# Research: sources/llvm-project/llvm/test/tools/obj2yaml/COFF/long-file-symbol.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/COFF/long-file-symbol.yaml`
Purpose: checks COFF file-symbol dumping when the `IMAGE_SYM_CLASS_FILE` auxiliary filename exceeds short-name storage. Important fields are `.file`, `SectionNumber: 65534`, and `File: filename_with_22_chars`; integration is pure `yaml2obj | obj2yaml`, with risk around string-table decoding and preserving long file names rather than truncating or mangling them.
