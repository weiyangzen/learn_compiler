# Research: sources/mold/test/rpath.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/rpath.sh`
Purpose: tests RPATH/RUNPATH path collection and deduplication. Important symbols/config: first executable combines `-rpath` and `-R` values into `/foo:/bar:/no/such/directory:/`; second deduplicates repeated `/foo`. Dependencies/integration: dynamic-path string normalization. Risks/study notes: confirms `-R` aliases `-rpath` here.
