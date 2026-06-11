# Research: sources/perfetto/src/trace_processor/importers/common/metadata_tracker.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/metadata_tracker.h`
Declares the metadata-scoped facade and a local Chrome metadata bundle counter. Important API distinction: fixed-key metadata uses `metadata::KeyId`, while dynamic metadata uses arbitrary interned string keys. Integration role is convenience plus per-context correctness. Study note: `GetMetadata` only supports single-valued types per comment, so callers should not expect list reconstruction here.
