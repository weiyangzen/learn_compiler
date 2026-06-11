# Research: sources/perfetto/include/perfetto/trace_processor/summarizer.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/trace_processor/summarizer.h`
Experimental abstract API for lazy structured-query materialization over a loaded trace. Important types are `SummarizerUpdateSpecResult`, `SummarizerQueryResult`, and virtual `Summarizer` with `UpdateSpec` and `Query`; comments document hash-based change detection, dependency propagation, and cleanup behavior. Dependencies are `base/export.h`, `base/status.h`, and standard containers; integration role is as a factory product of `TraceProcessor::CreateSummarizer`. Risk/study note: the header is explicitly marked unstable and currently only exposes query/spec management, not execution details.
