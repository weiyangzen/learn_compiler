# Research: sources/mold/test/run.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/run.sh`
Purpose: broad test of `mold-wrapper.so` and `./mold -run` behavior across compiler-driver and linker-wrapper scenarios. Important symbols/config: LD_PRELOAD-wrapped `$CC` should stamp mold into `.comment`; `mold -run` must set `MOLD_PATH` and redirect various `ld*` names/scripts selectively. Dependencies/integration: process-wrapper orchestration and name-based interception. Risks/study notes: many path-based cases make this a key integration test for wrapper tooling.
