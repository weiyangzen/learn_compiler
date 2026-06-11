# Research: sources/perfetto/ui/src/plugins/com.android.AndroidLockContention/lock_contention_sql.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidLockContention/lock_contention_sql.ts`
- Purpose: trace SQL bundle that defines the normalized contention model used by the lock-contention UI plugin.
- Key symbols/config: `LOCK_CONTENTION_SQL`; creates `android_lock_contention`, `android_all_lock_contentions`, `__android_lock_contention_owner_events`, `_all_lock_blocking_utids`, `android_all_lock_contention_thread_state`, and aggregation views for thread states and blocked functions.
- Dependencies: includes `intervals.intersect`, `android.monitor_contention`, `slices.with_context`; relies on `thread_slice`, `thread`, `thread_state`, and monitor-contention tables.
- Integration role: converts ART lock-contention slices plus monitor contention rows into a single owner-centric dataset with synthetic names and layout depths.
- Risks/study notes: parsing depends on slice-name patterns like `Lock contention*(owner tid: *)*`; owner thread inference is heuristic; interval joins exclude negative durations; synthetic labels differ for monitor vs non-monitor events, which matters for UI consistency.
