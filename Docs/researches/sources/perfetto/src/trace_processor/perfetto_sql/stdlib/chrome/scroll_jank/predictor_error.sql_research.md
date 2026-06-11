# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank/predictor_error.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank/predictor_error.sql`
Purpose: implements predictor-jank calculations from presented scroll deltas across triplets of consecutive frames. Important symbols: threshold functions `_get_slow_scroll_delta_threshold`, `_get_slow_scroll_janky_threshold`, `_get_fast_scroll_janky_threshold`, `_get_scroll_jank_threshold`, `_get_predictor_jank`; intermediate tables `_deltas_and_neighbors`, `_deltas_and_neighbors_with_threshold`; final table `chrome_predictor_error`. Dependencies: `chrome.scroll_jank.scroll_offsets` and specifically `chrome_presented_scroll_offsets`. Integration role: specialized metric layer comparing a frame’s delta against neighbors to quantify predictor-induced irregularity. Risks/study notes: logic excludes endpoints by requiring both neighbors; thresholds are hardcoded constants and the metric is sensitive to small-delta noise.
