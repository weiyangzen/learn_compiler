# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/winscope/transitions.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/winscope/transitions.sql`
Purpose: exposes WindowManager Shell transition participants and raw proto references. Important symbols: `android_window_manager_shell_transition_participants` and `android_window_manager_shell_transition_protos`, including before/after display, rotation, and bounds rect ids. Dependencies: `__intrinsic_window_manager_shell_transition_participants` and `_protos`. Integration role: connects transition ids to participant metadata and separately to stored proto payload references. Risks/study notes: this is a direct projection layer; consumers must join rect ids elsewhere and decode `base64_proto_id` outside this file.
