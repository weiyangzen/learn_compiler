# Research: sources/perfetto/src/tracing/core/trace_writer_impl.h

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/core/trace_writer_impl.h`
Purpose: declaration of the production `TraceWriter` implementation and its internal write-state machine. It also exposes test-only introspection through `drop_packets_for_testing()`.

Important symbols/config: inheritance from `TraceWriter`, `MessageFinalizationListener`, and `ScatteredStreamWriter::Delegate`; chunk/fragment bookkeeping; `patch_list_`; process-fork DCHECK via `process_id_`; and drop accounting via `drop_count_`. Dependencies span protozero streaming, tracing core types, and the arbiter.

Study/risk notes: the comments explain why root-message fragment sizing is handled here instead of by protozero. The biggest study point is separating logical packet boundaries from physical chunk boundaries and understanding how nested-message size patches survive chunk release.
