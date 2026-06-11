# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank/scroll_offsets.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank/scroll_offsets.sql`
Purpose: builds raw and presented scroll delta/offset tables from Chrome scroll-delta trace events. Important symbols: `chrome_scroll_input_deltas`, `chrome_scroll_input_offsets`, `chrome_scroll_presented_deltas`, and `chrome_presented_scroll_offsets`; cumulative offsets are computed with window sums. Dependencies: `chrome.event_latency` and `slice` events named `TranslateAndScaleWebInputEvent` and `InputHandlerProxy::HandleGestureScrollUpdate_Result`; joins with `chrome_gesture_scroll_updates`. Integration role: common data layer for scroll motion analysis, predictor error, and frame summaries. Risks/study notes: presented-frame aggregation uses presentation timestamp grouping and selects the last scroll update per timestamp via `ROW_NUMBER`, so multi-update frames are intentionally collapsed.
