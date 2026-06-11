# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/android_input.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/android_input.sql`
Purpose: reconstructs Android-side input pipeline stages leading into Chrome and joins them by Android input id. Important symbols: `_chrome_android_motion_input_reader_step`, `_chrome_android_motion_input_dispatcher_step`, `chrome_deliver_android_input_event`, and the combined `chrome_android_input` table. Dependencies: `thread_slice`; slice-name parsing using `instr`, `substr`, and `trim`; includes `slices.with_context` though this file does not visibly use its helpers. Integration role: provides OS-side timestamps (`InputReader`, `InputDispatcher`, `DeliverInputEvent`) used later by Chrome scroll/input analysis. Risks/study notes: extraction of `android_input_id` depends on slice-name formatting and simple string slicing, so trace format changes can silently break joins.
