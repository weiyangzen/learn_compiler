# Research: sources/llvm-project/llvm/unittests/DebugInfo/GSYM/GsymDataExtractorTest.cpp

Source group: `group-007240-c57db2571383`
Grouped report: `Docs/researches/groups/group-007240-c57db2571383_research.md`

## `sources/llvm-project/llvm/unittests/DebugInfo/GSYM/GsymDataExtractorTest.cpp`
- Purpose: unit coverage for `GsymDataExtractor` string-offset-width behavior, subrange construction, and both offset-pointer and cursor-based decoding paths.
- Important symbols: `getStringOffsetSize`, subrange constructor `GsymDataExtractor(Parent, Off, Size)`, `getStringOffset(uint64_t *)`, `getStringOffset(DataExtractor::Cursor &)`.
- Dependencies/integration: thin tests over `llvm::gsym::GsymDataExtractor`, plus LLVM error cursor machinery via `DataExtractor::Cursor`.
- Risks: expectations hard-code 1..8-byte little/big-endian reads from a raw byte sequence; if extractor semantics or allowed width ranges change, failures will be immediate.
- Study notes: confirms default string offset size is 8, subextractors preserve parent endianness/offset-width, and cursor reads must surface out-of-bounds via stored `Error`.
