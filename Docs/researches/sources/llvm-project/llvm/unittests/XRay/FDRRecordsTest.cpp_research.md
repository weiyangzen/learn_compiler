# Research: sources/llvm-project/llvm/unittests/XRay/FDRRecordsTest.cpp

Source group: `group-007271-5f24d0aaefa7`
Grouped report: `Docs/researches/groups/group-007271-5f24d0aaefa7_research.md`

## `sources/llvm-project/llvm/unittests/XRay/FDRRecordsTest.cpp`
- Purpose: higher-level integration tests combining `LogBuilder`, `BlockIndexer`, `BlockVerifier`, `BlockPrinter`, and `RecordPrinter`.
- Coverage/integration: builds realistic v5-era blocks with function and custom/typed event records, checks thread grouping in indexes, verifies block validity, and ensures printing yields non-empty output; this complements narrower unit tests by exercising the common end-to-end path from records to indexed/verified/printed blocks.
