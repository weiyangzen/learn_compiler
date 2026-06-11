# Research: sources/llvm-project/llvm/unittests/DebugInfo/GSYM/GSYMV2Test.cpp

Source group: `group-007240-c57db2571383`
Grouped report: `Docs/researches/groups/group-007240-c57db2571383_research.md`

## `sources/llvm-project/llvm/unittests/DebugInfo/GSYM/GSYMV2Test.cpp`
- Purpose: end-to-end and structural coverage for GSYM v2 creator/reader behavior, including encoding, decoding, alignment, manual binary parsing, cross-endian round-trips, V1/V2 conversion, and segment sizing.
- Important symbols: `checkError`, `encodeV2`, `decodeHeaderV2`, `decodeGlobalDataEntry`, `buildMinimalV2Binary`, `createAndReadV2`, `transferFunctions`, `fixupInlineInfoForTransfer`, `collectLookups`; main APIs under test are `GsymCreatorV2`, `HeaderV2`, `GlobalData`, `GsymReader`, `FunctionInfo`, `InlineInfo`, `LineTable`.
- Dependencies/integration: exercises writer-side `FileWriter`/`OutputAggregator`, reader-side `GsymDataExtractor`/`GsymReader`, and version interop with `GsymCreatorV1`; hand-crafted binaries make the tests sensitive to concrete on-disk ABI layout.
- Risks: many assertions are offset/layout exact, so header/global record size or section ordering changes will break tests even if semantics remain valid; manual patching of serialized bytes in truncation/error tests depends on fixed field widths.
- Study notes: useful as the clearest executable spec for v2 format expectations: header fields, `GlobalInfoType` sections, relative `AddrInfoOffsets`, UUID handling, alignment rules, swapped-endian support, and the requirement that V1/V2 transfer re-inserts strings/files instead of reusing raw offsets.
