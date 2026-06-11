# Research: sources/llvm-project/llvm/unittests/AsmParser/AsmParserTest.cpp

Source group: `group-007230-3c860c1e9d1a`
Grouped report: `Docs/researches/groups/group-007230-3c860c1e9d1a_research.md`

## `sources/llvm-project/llvm/unittests/AsmParser/AsmParserTest.cpp`
- Purpose: exercises public assembly-parser entrypoints beyond full-module parsing: constant/type parsing, slot mapping, parser context/source locations, DI expression body parsing, and invalid data layout recovery hooks.
- Important symbols: `parseAssemblyString`, `parseAssembly`, `parseConstantValue`, `parseType`, `parseTypeAtBeginning`, `parseDIExpressionBodyAtBeginning`, `SlotMapping`, and `AsmParserContext`. `ASSERT_EQ_LOC` compares `FileLocRange` values structurally.
- Dependencies: `AsmParserContext`, `Parser`, `SlotMapping`, IR constants/types/modules, `DebugInfoMetadata`, `DataLayout`, and `SourceMgr`.
- Integration role: validates the parser as both a full IR loader and a reusable library for tooling that parses standalone constants/types or needs source-to-IR location mapping.
- Risks/limits visible in tests: many cases assert exact diagnostic text, so wording changes are ABI-like for tests. Non-null-terminated input is a debug/death-test-only contract. Slot mapping is required for anonymous/named type resolution in standalone parse helpers.
- Study notes: the last test (`ParserObjectLocations`) is the main location-tracking contract: functions, blocks, instructions, arguments, and referenced values are all mapped back to source coordinates.
