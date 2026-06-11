# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank/scroll_jank_v3_cause.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank/scroll_jank_v3_cause.sql`
Purpose: identifies the child breakdown slice most responsible for extra duration in a janky frame versus a reference frame. Important symbols: `_direct_children_slice(parent_id)` and `chrome_get_v3_jank_cause_id(janky_slice_id, prev_slice_id)`. Dependencies: `slice` table only. Integration role: small but central heuristic primitive used by `scroll_jank_v3.sql` to assign a stage cause and subcause. Risks/study notes: matching is by direct-child `name` only, so duplicated child names or reordered structures can skew attribution; missing matches are treated as zero-duration in the reference frame.
