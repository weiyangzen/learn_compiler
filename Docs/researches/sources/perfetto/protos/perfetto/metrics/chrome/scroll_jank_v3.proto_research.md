# Research: sources/perfetto/protos/perfetto/metrics/chrome/scroll_jank_v3.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/chrome/scroll_jank_v3.proto`
Purpose: richer Chrome scroll-jank schema with trace-level and per-scroll frame statistics plus cause attribution. Key symbols: `ChromeScrollJankV3.Scroll`, nested `ScrollJankCause`, overall frame/jank counts, percentage, and vsync interval, all using unit annotations. Dependencies/integration: imports `custom_options.proto`; exposed as extension `chrome_scroll_jank_v3`. Risks/study notes: comments define several invariants such as cause count matching `num_janky_frames`; those are documentation-level and require producer validation.
