# Research: sources/llvm-project/llvm/unittests/Support/ConvertUTFTest.cpp

Source group: `group-007257-9f79d890e3c4`
Grouped report: `Docs/researches/groups/group-007257-9f79d890e3c4_research.md`

## `sources/llvm-project/llvm/unittests/Support/ConvertUTFTest.cpp`
- Purpose: large conformance/regression suite for Unicode conversion helpers, including BOM-aware UTF-16/32 to UTF-8 wrappers, UTF-8 to UTF-16/wide conversions, and low-level lenient UTF-8 decoding semantics.
- Important symbols: `convertUTF16ToUTF8String`, `convertUTF32ToUTF8String`, `convertUTF8ToUTF16String`, `ConvertUTF8toWide`, `convertWideToUTF8`, `hasUTF16ByteOrderMark`; helper paths call `ConvertUTF8toUTF32` and `ConvertUTF8toUTF32Partial` with `lenientConversion`, then compare scalar sequences and `ConversionResult`.
- Dependencies/integration: depends on `llvm/Support/ConvertUTF.h`, `ArrayRef`, and gtest; this functions as executable documentation for malformed-sequence recovery and replacement-character behavior.
- Risks/study notes: the lenient UTF-8 section is huge and intentionally exacting about maximal subpart handling, overlong encodings, surrogates, noncharacters, and partial-input exhaustion; changes here can affect diagnostics, source decoding, and parser robustness across LLVM.
