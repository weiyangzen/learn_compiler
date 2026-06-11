# Research: sources/perfetto/ui/src/plugins/com.android.AndroidLockContention/android_lock_contention_event_source.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidLockContention/android_lock_contention_event_source.ts`
- Purpose: query/caching layer for lock-contention details, merged owner views, monitor-thread-state summaries, and blocked-function summaries.
- Key symbols: `LockContentionDetails`, `ContentionState`, `ContentionBlockedFunction`, `AndroidLockContentionEventSource`, `use()`, `useMerged()`, `useAllDetails()`, `fetchDetails()`, `resolveEventId()`, `fetchMonitorDetails()`, `fetchFallbackDetails()`.
- Dependencies: `QuerySlot` and `SerialTaskQueue` for serialized cached queries; heavy use of trace SQL tables/views such as `android_monitor_contention_chain`, `android_all_lock_contentions`, `__android_lock_contention_owner_events`, `android_all_lock_contention_thread_state_by_txn`.
- Integration role: normalizes multiple contention sources into one UI-friendly shape, including owner-track URIs and optional Binder/navigation metadata.
- Risks/study notes: SQL is string-interpolated with ids/URIs-derived numbers; `fetchAllDetails()` is N+1 for monitor rows; some fields are defaulted aggressively (`''`, `'Unknown Thread'`, `undefined`), so callers should not treat emptiness as authoritative absence.
