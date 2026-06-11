# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/dmabuf_spans.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/dmabuf_spans.sql`
Purpose: exposes per-process `mem.dmabuf_rss` counter intervals. Key symbols: `_dmabuf_spans`; dependency is `counters.intervals`. Integration role: supplies intervalized dmabuf RSS data for other memory modules, especially heap-graph stats. Risks/study: only works when the `mem.dmabuf_rss` process counter track exists.
