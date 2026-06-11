# Research: sources/perfetto/ui/src/plugins/com.android.AndroidInputLifecycle/android_input_event_source.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidInputLifecycle/android_input_event_source.ts`
- Purpose: query-backed data source that materializes input-event lifecycle chains into UI rows with derived stage latencies and navigation targets.
- Key symbols: `AndroidInputEventSource`, `InputChainRow`, `NavTarget`, `use(sliceId)`, `fetchRows()`, `enrichAllDepths()`, `makeNav()`.
- Dependencies/integration: uses `QuerySlot` for keyed async caching, trace SQL function `_android_input_lifecycle_by_slice_id`, related-event utilities `getTrackUriForTrackId`/`enrichDepths`, and `Time`/`Duration` helpers.
- Risks/study notes: all stage deltas are derived from nullable timestamps, so partial chains are expected; `trackUri` resolution assumes track IDs can be mapped immediately; depth enrichment is a second async pass over collected navigation targets.
