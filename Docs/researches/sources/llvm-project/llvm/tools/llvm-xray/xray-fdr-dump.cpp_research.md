# Research: sources/llvm-project/llvm/tools/llvm-xray/xray-fdr-dump.cpp

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-xray/xray-fdr-dump.cpp`
Purpose: implements `llvm-xray fdr-dump`, a low-level dumper/verifier for FDR-mode trace logs.

Important symbols/configuration:
- CLI flags: positional input and `-verify`.
- Without `-verify`, records are streamed from `FileBasedRecordProducer` into `RecordPrinter`.
- With `-verify`, records are first collected, block-indexed (`BlockIndexer`), verified (`BlockVerifier`), and printed per block (`BlockPrinter`).

Dependencies/integration:
- Uses XRay FDR-specific libraries: `FDRRecordProducer`, `FDRRecordConsumer`, `FDRRecords`, `FileHeaderReader`, `BlockIndexer`, `BlockVerifier`, `RecordPrinter`.
- Reads the entire file through a memory-mapped region and `DataExtractor`.

Risks:
- The mapped-file lifetime is local but sufficient because all parsing happens synchronously.
- Verification path buffers all records in memory before block analysis.
- Partial parse failures in verify mode print already-collected records before returning the error.

Study notes:
- This is closer to binary-log forensics than the higher-level trace tools; useful when diagnosing malformed FDR logs.
