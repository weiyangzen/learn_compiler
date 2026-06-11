# Research: sources/perfetto/src/trace_processor/importers/etm/etm_v4_stream_demultiplexer.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/etm_v4_stream_demultiplexer.cc`
Purpose: ETM AUX tokenizer/demultiplexer for perf imports. It parses `AUXTRACE_INFO` into per-CPU `Configuration`s, validates trace IDs/context-ID support, initializes `EtmTracker`, creates one `EtmV4Stream` per CPU, and attaches them to a shared `FrameDecoder`.
Integration: entry point that adapts perf AUX infrastructure to ETM-specific streams. Risks/study notes: duplicate CPU IDs or trace IDs are hard errors; only CPU-bound AUX streams are supported; ETR framed data and TRBE raw data are both documented explicitly here.
