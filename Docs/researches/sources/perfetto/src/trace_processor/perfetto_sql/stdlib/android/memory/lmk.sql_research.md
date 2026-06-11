# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/lmk.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/lmk.sql`
Purpose: unifies multiple generations of low-memory-kill instrumentation into one table. Key symbols: `_android_lmk_kill_reason_string`, `_lmk_instant_events`, `_legacy_lmk_events`, `_kill_one_process_events`, selector view `_android_lmk_events`, final `android_lmk_events`; dependency is `android.oom_adjuster`. Integration role: chooses the best available LMK source at query time and annotates kills with process identity and OOM score. Risks/study: precedence is “instant track, else legacy slices, else deprecated counter”; mixed traces or missing process lifetime data can leave ambiguous process joins.
