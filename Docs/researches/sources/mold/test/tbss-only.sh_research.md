# Research: sources/mold/test/tbss-only.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tbss-only.sh`
Purpose: checks outputs with TBSS and a large aligned data.rel.ro section still link/run. Important symbols/config: thread-local `foo` and aligned `bar` in `.data.rel.ro.bar`; trivial `main`. Dependencies/integration: TLS+BSS layout edge case. Risks/study notes: mainly crash/layout regression.
