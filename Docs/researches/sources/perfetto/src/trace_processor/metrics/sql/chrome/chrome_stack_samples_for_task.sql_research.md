# Research: sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_stack_samples_for_task.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/chrome/chrome_stack_samples_for_task.sql`
- Purpose: extracts timestamped stack frames that occurred while a named Chrome task was running on a named thread.
- Important symbols/config: params `{{target_duration_ms}}`, `{{thread_name}}`, `{{task_name}}`; helper `describe_symbol`; views `chrome_targeted_task`, `chrome_non_symbolized_frames`, `chrome_thread_symbolized_child_frames`, `chrome_non_symbolized_frames_timed`, `all_frames`, `chrome_stack_samples_for_task`.
- Dependencies/integration: imports `chrome.tasks`; joins stack-profile tables, CPU profile samples, and ancestor callsite expansion.
- Risks/study notes: timestamp is propagated from leaf sample frames to ancestors after the fact; matching is exact on task full name and thread name, so naming drift breaks results.
