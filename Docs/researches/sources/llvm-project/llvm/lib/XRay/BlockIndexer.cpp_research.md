# Research: sources/llvm-project/llvm/lib/XRay/BlockIndexer.cpp

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/lib/XRay/BlockIndexer.cpp`
- Purpose: groups FDR records into per-process/per-thread blocks by implementing `RecordVisitor` methods on `BlockIndexer`.
- Key symbols/config: `CurrentBlock`, `Indices`, `visit(NewBufferRecord)`, and `flush()` define block boundaries; `WallclockRecord` is stored separately for later ordering.
- Dependencies/integration: consumes `FDRRecords` visitor callbacks and feeds `Trace.cpp`’s FDR reconstruction pipeline.
- Risks/study notes: `flush()` is the only place state is persisted, so missing a final flush loses a block; PID/TID defaults to `0` until seen, which matters for malformed streams.
