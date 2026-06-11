# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/wakeups.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/wakeups.sql`
Purpose: defines `android_wakeups`, a parsed/expanded wakeup attribution table that correlates kernel wakeup strings, on-device attribution, and suspend backoff state from Android suspend traces. Important symbols: the pipeline of CTEs `wakeup_reason` through `step8`; `type` classification (`normal`, `abort_pending`, `abort_last_active`, `abort_other`); duration logic in `step4`; and final IRQ stripping via `str_split(item, ' ', 1)`. Dependencies: `INCLUDE PERFETTO MODULE android.suspend`, plus base tables like `track`, `instant`, and `android_suspend_state`. Integration role: converts low-level instant events into a query-friendly attribution table for wake/suspend analysis. Risks/study notes: parsing depends on exact string formats and hardcoded `substr` offsets, only expands up to four parsed items (`item_0..item_3`), and backoff association relies on temporal adjacency via `lag(raw_backoff)` rather than an explicit key.
