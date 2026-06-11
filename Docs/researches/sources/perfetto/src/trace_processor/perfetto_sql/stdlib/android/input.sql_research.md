# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/input.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/input.sql`
Purpose: builds Android input-pipeline analysis from raw `slice`/thread/process/frame timeline data into end-to-end latency tables. Key symbols: `_input_message_sent`, `_input_message_received`, `_input_read_time`, `_event_seq_to_input_event_id`, `_input_event_id_to_android_frame`, `_normalize_event_channel`, `android_input_events`, and `_android_input_lifecycle_by_slice_id`; dependencies are `android.frames.timeline`, `intervals.intersect`, and `slices.with_context`. Integration role: correlates OS dispatch, app receive/ACK, frame production, and intrinsic `__intrinsic_android_*input*` tables into queryable views. Risks/study: many joins depend on fragile slice-name parsing, channel normalization heuristics, and speculative frame matching for non-vsync-aligned events, so partial traces can yield NULLs or false associations.
