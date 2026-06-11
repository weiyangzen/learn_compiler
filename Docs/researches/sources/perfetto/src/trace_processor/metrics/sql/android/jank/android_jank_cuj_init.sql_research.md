# Research: sources/perfetto/src/trace_processor/metrics/sql/android/jank/android_jank_cuj_init.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/android_jank_cuj_init.sql`
This is the orchestration entrypoint for CUJ/jank analysis. It runs process metadata, base CUJ discovery, thread/slice extraction, CUJ boundary derivation, frame construction, generic CUJ slice extraction, query helpers, and post-CUJ counter matching via a chain of `RUN_METRIC`/`INCLUDE PERFETTO MODULE` calls. Integration role is setup/bootstrap rather than direct metric output; study note: the visible value is the dependency graph it establishes.
