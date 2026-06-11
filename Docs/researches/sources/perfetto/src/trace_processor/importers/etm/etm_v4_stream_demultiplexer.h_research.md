# Research: sources/perfetto/src/trace_processor/importers/etm/etm_v4_stream_demultiplexer.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/etm_v4_stream_demultiplexer.h`
Purpose: minimal factory declaration exposing `CreateEtmV4StreamDemultiplexer`. Integration role is to hide the internal concrete tokenizer class behind the perf importer interface.
Study note: all implementation and validation logic lives in the `.cc`; the header is intentionally narrow.
