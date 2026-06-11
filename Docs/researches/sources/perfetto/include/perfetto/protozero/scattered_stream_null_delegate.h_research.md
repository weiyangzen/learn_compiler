# Research: sources/perfetto/include/perfetto/protozero/scattered_stream_null_delegate.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/protozero/scattered_stream_null_delegate.h`
- Purpose: sink delegate that hands the writer a reusable heap chunk while discarding semantic output, useful when serialized bytes are intentionally ignored.
- Key symbols: `ScatteredStreamWriterNullDelegate`, constructor chunk sizing, `GetNewBuffer()`.
- Dependencies/integration: implements `ScatteredStreamWriter::Delegate`; uses one owned `chunk_`.
- Risks/study notes: header exposes only the contract, not allocation/reuse policy details; effective behavior depends on implementation not shown here.
