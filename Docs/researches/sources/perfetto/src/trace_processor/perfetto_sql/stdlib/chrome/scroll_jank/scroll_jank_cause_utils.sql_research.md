# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank/scroll_jank_cause_utils.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank/scroll_jank_cause_utils.sql`
Purpose: helper utilities for mapping abstract process/thread labels to concrete processes and candidate threads for a given EventLatency. Important symbols: `_get_process_id_for_surfaceflinger`, table `_process_type_to_name`, functions `_get_process_name`, `_get_process_glob`, `_get_process_id_by_type`, `_get_renderer_upid_for_event_latency`, `_processes_by_type_for_event_latency`, and public function `chrome_select_scroll_jank_cause_thread`. Dependencies: `slices.with_context`, `process`, `process_slice`, `thread`, `thread_slice`, `slice`. Integration role: infrastructure for cross-process jank-cause lookups, especially Browser/GPU/Renderer resolution. Risks/study notes: process identification is name/glob based and assumes one relevant browser/GPU instance; comments explicitly note multi-Chrome/WebView ambiguity.
