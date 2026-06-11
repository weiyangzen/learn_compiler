# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/winscope/inputmethod.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/winscope/inputmethod.sql`
Purpose: exposes Android input method dumps as public Perfetto views. Important symbols: `android_inputmethod_clients`, `android_inputmethod_manager_service`, and `android_inputmethod_service`, each forwarding `id`, `ts`, and `arg_set_id` from corresponding `__intrinsic_*` tables. Dependencies: intrinsic parser-provided tables only. Integration role: thin schema wrappers that stabilize names and comments for consumers. Risks/study notes: there is no transformation or validation here, so semantics depend entirely on the intrinsic tables’ schema and parser correctness.
