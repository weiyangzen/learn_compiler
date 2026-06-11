# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/chrome_scrolls_v4.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/chrome_scrolls_v4.sql`
Purpose: adapts `chrome_scroll_update_info` into a frame-centric schema aligned with Chrome’s scroll jank v4 model. Important symbols: macros `_if_real_first_scroll_update`, `_if_damaging_frame`, `_stage_dur_delta_v4`, and table `chrome_scroll_frame_info_v4`; fields are selectively nulled for synthetic first updates or non-damaging frames based on `chrome_scroll_jank_v4_results`. Dependencies: `chrome.chrome_scrolls` and `chrome.scroll_jank_v4`. Integration role: provides the v4-compatible, causality-aware frame breakdown used by newer jank analysis/tagging. Risks/study notes: correctness depends on external classification columns such as `first_scroll_update_type` and `damage_type`; many columns deliberately become `NULL`, so consumers must not assume full population.
