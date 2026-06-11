# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/process_metadata.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/process_metadata.sql`
Purpose: maps processes to Android package/user metadata and identifies kernel tasks. Key symbols: `_uid_package_count`, `_app_id_to_base_package`, `_android_package_for_process`, `_android_kernel_tasks`, `android_is_kernel_task`, `android_process_metadata`; dependency is `android.user_list`. Integration role: this is the main process-to-package identity layer used by startup and other app-centric modules. Risks/study: package matching uses UID plus prefix/name heuristics, including isolated-process fallback; missing `package_list` data weakens attribution.
