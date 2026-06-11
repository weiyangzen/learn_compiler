# Research: sources/perfetto/src/trace_processor/importers/systrace/systrace_trace_parser.cc

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_trace_parser.cc`
Purpose: chunked reader for full systrace text or HTML traces, extracting lines, tokenizing them, clock-normalizing timestamps, and feeding the sorter.

Important symbols/configuration: `SystraceLineSink`, `SplitOnSpaces`, `IsProcessDumpShortHeader`, `IsProcessDumpLongHeader`, `IsCpusHeaderLine`, and `SystraceTraceParser::Parse`; parse states distinguish HTML wrapper, trace section, process dump, cgroup dump, and end-of-trace.

Dependencies/integration: uses `SystraceLineTokenizer`, `SystraceLineParser`, `TraceSorter`, `ClockTracker`, `ProcessTracker`, and `StatsTracker`; process dump lines enrich thread/process metadata.

Risks: `state_ == kBeforeParse` dereferences `partial_buf_[0]` after header stripping, so correctness assumes the buffer is non-empty once this point is reached; HTML/process-dump parsing is line-based and intentionally partial.

Study notes: this file is the transport/container parser, not the marker parser; it also imports process metadata from systrace HTML dumps, which later metrics may rely on.
