# Research: sources/mold/test/shared-abs-sym.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/shared-abs-sym.sh`
Purpose: tests runtime binding of absolute symbols exported from shared libraries. Important symbols/config: two DSOs define absolute `foo = 3` and `foo = 5`; after swapping the on-disk library copy, existing executables should print updated addresses in both PIE and non-PIE cases. Dependencies/integration: dynamic lookup of STT_NOTYPE/ABS-like symbols. Risks/study notes: marked flaky on FreeBSD.
