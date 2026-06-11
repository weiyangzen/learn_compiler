# Research: sources/llvm-project/llvm/tools/obj2yaml/offload2yaml.cpp

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/obj2yaml/offload2yaml.cpp`
Purpose: converts one or more concatenated `OffloadBinary` payloads into `OffloadYAML::Binary`.  
Important symbols/deps: `populateYAML()`, internal `dump()`, public `offload2yaml()`; depends on `Object/OffloadBinary.h`, `ObjectYAML/OffloadYAML.h`, `MemoryBufferRef`, `UniqueStringSaver`, and `BumpPtrAllocator`.  
Integration/risk/study notes: the loop advances by `Binaries[0]->getSize()`, so correct producer-reported sizes are critical; string-key/value tables are interned through `UniqueStringSaver`, and opaque image bytes are preserved verbatim in YAML content.
