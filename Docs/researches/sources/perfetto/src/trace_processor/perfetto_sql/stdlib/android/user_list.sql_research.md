# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/user_list.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/user_list.sql`
Purpose: exposes Android user identities/types from the intrinsic user-list data source. Key symbol: `android_user_list`. Integration role: joins process metadata to Android multi-user context. Risks/study: availability depends on the `android.user_list` data source; the comment notes this is Android-user, not Linux-UID, semantics.
