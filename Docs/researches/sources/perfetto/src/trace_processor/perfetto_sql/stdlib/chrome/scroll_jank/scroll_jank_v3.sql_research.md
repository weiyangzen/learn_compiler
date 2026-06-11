# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank/scroll_jank_v3.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank/scroll_jank_v3.sql`
Purpose: implements Chrome’s older v3 scroll-jank metric and supporting frame/delta models. Important symbols: `_presented_gesture_scrolls`, `chrome_presented_gesture_scrolls`, `chrome_scroll_updates_with_deltas`, `chrome_full_frame_view`, `chrome_full_frame_delta_view`, `chrome_merged_frame_view`, `chrome_frame_info_with_delay`, `chrome_vsyncs`, `chrome_janky_frames_no_cause`, `chrome_janky_frames_no_subcause`, `chrome_janky_frames`, `chrome_janky_frames_percentage`, and `chrome_frames_per_scroll`. Dependencies: `chrome.metadata`, `chrome.scroll_jank.scroll_jank_v3_cause`, `chrome.event_latency`, plus raw slices named `InputHandlerProxy::HandleGestureScrollUpdate_Result`. Integration role: legacy end-to-end jank metric pipeline from presented scroll frames through root-cause inference and percentage stats. Risks/study notes: several heuristics are visible: vsync inferred from min observed interval, jank threshold set at `vsync + vsync/2`, cause inference compares child-stage duration deltas against the previous frame.
