# Research: sources/llvm-project/llvm/unittests/XRay/FDRBlockIndexerTest.cpp

Source group: `group-007271-5f24d0aaefa7`
Grouped report: `Docs/researches/groups/group-007271-5f24d0aaefa7_research.md`

## `sources/llvm-project/llvm/unittests/XRay/FDRBlockIndexerTest.cpp`
- Purpose: checks `xray::BlockIndexer` on synthetic FDR v3 blocks built with `LogBuilder`.
- Coverage/integration: verifies indexing by `(pid, tid)` and that `BufferExtents` is excluded from indexed record counts while per-thread block grouping is preserved across flushes; explicit FIXME notes older v1/v2 formats are not yet covered here.
