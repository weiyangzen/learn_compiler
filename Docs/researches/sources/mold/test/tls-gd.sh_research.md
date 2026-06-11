# Research: sources/mold/test/tls-gd.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-gd.sh`
Purpose: broad GD TLS test matrix across optimization levels, shared-vs-static links, and relaxation toggles. Important symbols/config: executable and two DSOs share/access `x1`..`x6`; all variants must print `1 2 3 4 5 6`. Dependencies/integration: central global-dynamic TLS regression suite. Risks/study notes: static and dynamic cases make it a key reference.
