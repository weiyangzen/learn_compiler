# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank_tagging.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank_tagging.sql`
Purpose: assigns heuristic tags to janky scroll frames for both v1 and v4 scroll-jank models and consolidates them. Important symbols: macros `_prepare_janky_scroll_frames`, `_chrome_scroll_jank_tag_long_stage`, `_assign_scroll_jank_tags_to_frames`, `_consolidate_tagged_janky_scroll_frames`; tables `_chrome_janky_scroll_frames`, `_chrome_janky_scroll_frames_v4`, `chrome_scroll_jank_tags`, `chrome_scroll_jank_tags_v4`, `chrome_tagged_janky_scroll_frames`, and `chrome_tagged_janky_scroll_frames_v4`. Dependencies: `chrome.chrome_scrolls`, `chrome.chrome_scrolls_v4`, `chrome.graphics_pipeline`, `time.conversion`; v1 tagging also inspects dropped-frame reasons via graphics-pipeline steps. Integration role: produces lightweight cause labels suitable for UI surfacing or aggregate diagnosis rather than hard root-cause proof. Risks/study notes: thresholds are heuristic and hardcoded; tags are non-exclusive; v4 support intentionally omits the dropped-previous-frame logic noted in a TODO.
