# Research: sources/mold/test/init-in-dso.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/init-in-dso.sh`
Purpose: ensures `-init,foo` on an executable is ignored when `foo` comes from a DSO input. Important symbols/config: shared `a.so` defines `foo`, exe linked with `-init,foo`; dynamic section must not show `(INIT)`. Dependencies/integration: resolution scope for init symbol must be local-to-output, not imported. Risks/study notes: negative case for overly permissive init lookup.
