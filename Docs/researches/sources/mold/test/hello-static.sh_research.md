# Research: sources/mold/test/hello-static.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/hello-static.sh`
Purpose: basic static hello-world regression. Important symbols/config: guarded by `test_cflags -static`, then links/runs static executable. Dependencies/integration: baseline for static runtime/startup correctness. Risks/study notes: useful as a fast signal for static-link breakage.
