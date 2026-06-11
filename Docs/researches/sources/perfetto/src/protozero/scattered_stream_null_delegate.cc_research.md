# Research: sources/perfetto/src/protozero/scattered_stream_null_delegate.cc

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/scattered_stream_null_delegate.cc`
Purpose: no-op `ScatteredStreamWriter::Delegate` that always hands out the same memory block. Important symbols: `ScatteredStreamWriterNullDelegate`, stored `chunk_`, and `GetNewBuffer`. Integration role: fallback sink for teardown or resource-exhaustion paths where callers should be able to keep writing without null checks; risk is intentional data overwrite, so it is only safe when serialized output is being discarded.
