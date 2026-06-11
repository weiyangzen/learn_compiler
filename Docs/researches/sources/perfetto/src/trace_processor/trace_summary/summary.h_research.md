# Research: sources/perfetto/src/trace_processor/trace_summary/summary.h

Source group: `group-007538-cc9150536e7f`
Grouped report: `Docs/researches/groups/group-007538-cc9150536e7f_research.md`

## `sources/perfetto/src/trace_processor/trace_summary/summary.h`
- Purpose: declaration of the one-shot summary API implementation.
- Important symbols: `summary::Summarize`.
- Dependencies: `TraceProcessor`, basic types carrying computation/spec/output options, descriptor pool.
- Integration role: narrow bridge between TP public API and `summary.cc`.
- Risks/study notes: no policy here; all semantics are in `summary.cc`, so changes to summarization behavior will not be visible from the header alone.
