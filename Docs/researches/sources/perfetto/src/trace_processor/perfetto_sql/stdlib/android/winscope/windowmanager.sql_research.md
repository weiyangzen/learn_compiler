# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/winscope/windowmanager.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/winscope/windowmanager.sql`
Purpose: exposes Android WindowManager snapshots and window-container hierarchy. Important symbols: `android_windowmanager` and `android_windowmanager_windowcontainer`; the latter carries parent/child relationships via `token`, `parent_token`, and `child_index`, plus `window_rect_id` and `container_type`. Dependencies: `__intrinsic_windowmanager` and `__intrinsic_windowmanager_windowcontainer`. Integration role: base relational schema for WindowManager snapshot inspection and hierarchy traversal. Risks/study notes: hierarchy is token-based, so consumers need to reconstruct trees themselves; raw proto ids remain opaque here.
