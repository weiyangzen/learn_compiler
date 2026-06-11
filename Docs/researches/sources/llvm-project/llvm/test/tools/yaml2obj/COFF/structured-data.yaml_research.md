# Research: sources/llvm-project/llvm/test/tools/yaml2obj/COFF/structured-data.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/structured-data.yaml`
Purpose: positive COFF test for generic `StructuredData` emission into raw section bytes. Important payload kinds: `UInt32` and raw `Binary`, verified through `.rdata` hex dump. Integration role: base coverage for higher-level structured section emitters like `LoadConfig`. Study note: useful as the simplest reference for endianness/layout of structured-data primitives.
