# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/viz/tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/viz/tests.py`
Purpose: validates track-ordering metadata and derived ordering groups for visualization summaries. Important symbols are three inline traces (`chronological_trace`, `explicit_trace`, `lexicographic_trace`), `child_ordering`, `sibling_order_rank`, and module `viz.summary.track_event` exposing `_track_event_tracks_ordered_groups`. Dependencies are `track_descriptor` / `track_event` packets, `EXTRACT_ARG` over `source_arg_set_id`, and one external fixture `track_event_tracks_ordering.textproto`. Integration role is to pin how visualization ordering is inferred from raw track metadata and how descriptions propagate into ordered-group summaries. Risks/study notes: ordering IDs are part of the golden contract; combined-trace tests show root groups themselves are ordered when multiple ordering modes coexist.
