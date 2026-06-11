# Research: sources/perfetto/ui/src/plugins/com.android.AndroidBinderViz/details_panel.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidBinderViz/details_panel.ts`
- Purpose: binder transaction details panel that augments generic slice details with binder interface/method and role.
- Key symbols: `BinderSliceDetailsPanel`, `getBinderTxnDetails()`, `BinderTxnDetails`.
- Dependencies/integration: uses `getSlice()`/`renderDetails()` shared slice helpers, queries `android_binder_txns`, and renders `TrackEventRef`.
- Risks/study notes: role detection is SQL-based from either `binder_txn_id` or `binder_reply_id`; if lookup fails, panel falls back to generic slice details only.
