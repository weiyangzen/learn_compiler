# Research: sources/perfetto/src/trace_processor/trace_summary/summarizer.h

Source group: `group-007538-cc9150536e7f`
Grouped report: `Docs/researches/groups/group-007538-cc9150536e7f_research.md`

## `sources/perfetto/src/trace_processor/trace_summary/summarizer.h`
- Purpose: declaration of the internal lazy summarizer implementation and its per-query state model.
- Important symbols: `SummarizerImpl`, nested `QueryState`, `ShouldUseView`, `UpdateSpec`, `Query`, and private helpers for hashing/materialization/dependency collection/cleanup.
- State model: each query tracks current/old table names, proto hash/data, dependency ids, materialization flag, view/table choice, row/schema/timing data, and generated SQL/textproto strings.
- Dependencies: public `Summarizer` interface, TP `DescriptorPool`, `TraceProcessor`, `StructuredQueryGenerator`, `base::FlatHashMap`.
- Integration role: formalizes the lazy-sync contract used by clients that repeatedly update specs and query only selected nodes.
- Risks/study notes: comments make the invalidation model explicit: changes propagate transitively through `inner_query_ids`, and cleanup is destructor-driven.
