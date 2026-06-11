# Research: sources/mold/test/init-array-priorities.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/init-array-priorities.sh`
Purpose: verifies GNU constructor/destructor priorities map to runtime order. Important symbols/config: constructors at priorities `1000`, `10000`, and default; destructors likewise; runtime must print `21348756`. Dependencies/integration: skipped on musl because it lacks GNU priority semantics. Risks/study notes: concise study case for init/fini priority ordering.
