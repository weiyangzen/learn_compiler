# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_lmk.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_lmk.sql`
Purpose: summarizes LMK events overall and by oom score, plus count of kernel oom-kill instants.

Important symbols/configuration: includes `android.memory.lmk`; `lmk_counts` groups `android_lmk_events` by `oom_score_adj`; output also queries `instant` for `mem.oom_kill`.

Dependencies/integration: relies on LMK events module and on systrace/parser promotion of `mem.oom_kill` instants.

Risks: combines two related but distinct sources (`android_lmk_events` and `instant` table) with potentially different coverage.

Study notes: good downstream evidence that systrace LMK special-casing matters.
