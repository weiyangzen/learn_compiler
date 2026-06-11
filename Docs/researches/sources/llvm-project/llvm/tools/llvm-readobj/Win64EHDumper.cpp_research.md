# Research: sources/llvm-project/llvm/tools/llvm-readobj/Win64EHDumper.cpp

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/Win64EHDumper.cpp`
- Purpose: parses and prints Win64 exception-handling metadata from COFF `.pdata` / unwind info.
- Key symbols/config: unwind enum tables, helpers like `getNumUsedSlots`, `getUnwindCodeTypeName`, `formatSymbol`, `resolveRelocation`, and `getSectionContaining`; `Dumper::printRuntimeFunction*` and `printUnwindInfo` implement the main rendering flow.
- Integration, risks, study notes: depends on `COFFObjectFile`, `Win64EH` structs, and a caller-supplied symbol resolver. Parsing is done with raw pointer casts into section contents, and some relocation-resolution failures are ignored, so malformed inputs can produce partial or misleading output.
