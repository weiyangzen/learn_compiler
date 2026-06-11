# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/thread.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/thread.sql`
Purpose: standardizes thread names and detects thread-creation bursts. Key symbols: `android_standardize_thread_name`, `_android_thread_creation_spam_per_thread`, `_android_thread_creation_spam_per_process`. Integration role: utility layer for thread-name aggregation and thread-churn diagnostics. Risks/study: name normalization is coarse and prefix-based, so unrelated pools can collapse; spam detection uses sliding windows over `thread.start_ts` and optional short-lived-thread filtering.
