# Research: sources/perfetto/src/trace_processor/importers/simpleperf_proto/simpleperf_proto_tokenizer.cc

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/simpleperf_proto/simpleperf_proto_tokenizer.cc`
Purpose: chunked reader/tokenizer for the simpleperf proto file format. It validates a simple custom container (`"SIMPLEPERF"` magic, version, record sizes), extracts metadata records eagerly, timestamps data records, and sends them to the sorter.

Important symbols/configuration: state machine over `kExpectingMagic`, `kExpectingVersion`, `kExpectingRecordSize`, `kExpectingRecord`, `kFinished`; `ParseRecord` special-cases `file`, `meta_info`, and `lost` records in-tokenizer, while `sample`, `context_switch`, and `thread` records become `SimpleperfProtoEvent`s. Timestamps are converted from monotonic clock via `ClockTracker::ToTraceTime`, and thread records inherit `last_seen_timestamp_`. Risks/study notes: raw header parsing uses `reinterpret_cast` on byte buffers, which assumes host endianness/alignment compatible with file encoding; thread records before any timestamped record get timestamp 0.
