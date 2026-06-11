# Research: sources/llvm-project/llvm/unittests/Support/ConvertEBCDICTest.cpp

Source group: `group-007257-9f79d890e3c4`
Grouped report: `Docs/researches/groups/group-007257-9f79d890e3c4_research.md`

## `sources/llvm-project/llvm/unittests/Support/ConvertEBCDICTest.cpp`
- Purpose: checks bidirectional conversion between UTF-8/ASCII-like source strings and EBCDIC code page 1047.
- Important symbols: `ConverterEBCDIC::convertToEBCDIC` and `convertToUTF8`; test vectors include basic ASCII, full alphabet, selected accented Latin characters, and an unrepresentable Cyrillic example that must return `std::errc::illegal_byte_sequence`.
- Dependencies/integration: uses `SmallString` and gtest; functions under test likely back z/OS or mainframe-target text handling in Support.
- Risks/study notes: coverage is table-driven but narrow; failure behavior is only asserted for a single unsupported character class, so mapping-table changes need careful compatibility review.
