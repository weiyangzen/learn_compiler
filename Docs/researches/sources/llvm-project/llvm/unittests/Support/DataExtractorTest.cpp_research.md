# Research: sources/llvm-project/llvm/unittests/Support/DataExtractorTest.cpp

Source group: `group-007257-9f79d890e3c4`
Grouped report: `Docs/researches/groups/group-007257-9f79d890e3c4_research.md`

## `sources/llvm-project/llvm/unittests/Support/DataExtractorTest.cpp`
- Purpose: comprehensive validation of `DataExtractor` for endian-aware integer reads, signed/unsigned extraction, strings, LEB128, cursor-based error propagation, fixed-length strings, byte slices, skipping, EOF, and size reporting.
- Important symbols: `getU8/U16/U24/U32/U64`, `getUnsigned`, `getSigned`, `getCStr`, `getCStrRef`, `getFixedLengthString`, `getBytes`, `getULEB128`, `getSLEB128`, `skip`, `eof`, and `DataExtractor::Cursor` with `tell`, `seek`, `takeError`; death tests assert ABI-breaking debug checks on unchecked cursors.
- Dependencies/integration: uses `llvm/Support/DataExtractor.h` and LLVM testing error matchers; this is a core binary-parsing contract suite.
- Risks/study notes: cursor semantics are deliberately strict: failed reads must not advance offsets, and errors persist until consumed; malformed-LEB128 error text and cursor-destruction assertions are high-signal behaviors for downstream binary parsers.
