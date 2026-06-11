# Research: sources/perfetto/src/trace_processor/importers/etw/etw_tokenizer.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etw/etw_tokenizer.cc`
Purpose: ETW bundle/event tokenizer that extracts per-event CPU and timestamp, validates CPU bounds, and forwards raw event slices to the module context as `TracePacketData`. `TokenizeEtwBundle` iterates bundle events; `TokenizeEtwEvent` handles fallback CPU inheritance from the bundle.
Integration: first ETW-specific stage after raw packet field extraction. Risks/study notes: timestamps are just cast to `int64_t` here, with no visible clock conversion; missing CPU or timestamp is treated as parse failure.
