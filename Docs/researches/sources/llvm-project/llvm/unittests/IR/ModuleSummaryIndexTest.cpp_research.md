# Research: sources/llvm-project/llvm/unittests/IR/ModuleSummaryIndexTest.cpp

Source group: `group-007249-c1e6d934a866`
Grouped report: `Docs/researches/groups/group-007249-c1e6d934a866_research.md`

## `sources/llvm-project/llvm/unittests/IR/ModuleSummaryIndexTest.cpp`

- Purpose: focused regression test for `ModuleSummaryIndex` assembly parsing and memprof summary printing.
- Important symbols/configuration: `makeLLVMIndex()` wraps `parseSummaryIndexAssemblyString` and reports `SMDiagnostic` on failure. The only test, `MemProfSummaryPrinting`, parses a synthetic summary containing one allocation summary and one caller summary with memprof/callsite data.
- Dependencies: `llvm/IR/ModuleSummaryIndex.h`, `llvm/AsmParser/Parser.h`, `llvm/Support/SourceMgr.h`, gtest, and `raw_string_ostream`.
- Integration role: locks down the textual form of `FunctionSummary` memprof-related records by iterating `callsites()` and `allocs()` and streaming each element. This is important for summary-index assembly round-tripping and for tooling that relies on stable diagnostic/debug output.
- Risks: the assertion is formatting-sensitive and also encodes normalization behavior visible in the expected output: parsed `stackIds` and `versions` are printed in a transformed internal form rather than verbatim from the assembly snippet. Any parser/printer change here will break the test even if semantics stay close.
