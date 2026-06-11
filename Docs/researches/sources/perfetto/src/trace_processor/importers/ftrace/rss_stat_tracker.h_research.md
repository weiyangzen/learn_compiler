# Research: sources/perfetto/src/trace_processor/importers/ftrace/rss_stat_tracker.h

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/rss_stat_tracker.h`
- Purpose: declares RSS-stat parsing APIs and the `mm_id` association cache.
- Important symbols: `FindUtidForMmId` is the private resolver backing the higher-level parse methods.
- Dependencies/integration: stores `base::FlatHashMap<int64_t, UniqueTid>` and uses `protozero::ConstBytes`.
- Risks/study notes: cached ownership is stateful across the trace; header makes clear this tracker is not purely functional.
