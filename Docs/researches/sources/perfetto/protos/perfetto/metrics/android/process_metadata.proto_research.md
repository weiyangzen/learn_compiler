# Research: sources/perfetto/protos/perfetto/metrics/android/process_metadata.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/process_metadata.proto`
Purpose: central reusable process descriptor shared across multiple Android metrics. Key symbols: `AndroidProcessMetadata` fields for process name, uid, Android multiuser info, `pid`, kernel-task flag, and nested `Package` with `package_name`, `apk_version_code`, `debuggable`; fields `3,4,5,6,8` are reserved. Dependencies/integration: imported by `profiler_smaps`, `startup_metric`, `thread_time_in_state_metric`, and many additional metrics in the merged/root schemas. Risks/study notes: this is effectively ABI-like shared metadata, so reserved tags must remain untouched; comments mention `packages_for_uid`, but that field is not present here, so consumers should not expect full package-sharing context from this proto alone.
