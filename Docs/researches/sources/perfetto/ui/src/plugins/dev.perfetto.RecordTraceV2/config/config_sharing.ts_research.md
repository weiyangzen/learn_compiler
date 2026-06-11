# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/config/config_sharing.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/config/config_sharing.ts`
- Purpose: share-record-config flow that uploads a session config JSON and shows a permalink.
- Important symbols: `SHARE_SUBPAGE = 'share'`, `shareRecordConfig()`, `GcsUploader`, modal with `CopyableLink`.
- Dependencies/integration: expects a `RecordSessionSchema` and uses browser `confirm()` plus GCS upload helper.
- Risks/study notes: deliberately warns that generated links are public and undeletable; sharing is session-config only, not global plugin state.
