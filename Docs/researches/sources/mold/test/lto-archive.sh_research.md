# Research: sources/mold/test/lto-archive.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/lto-archive.sh`
Purpose: checks archive member extraction still works for GCC LTO objects and unused members remain excluded. Important symbols/config: archive contains `hello` and `howdy`; main calls only `hello`, runtime prints hello, `nm` must not show `howdy`. Dependencies/integration: archive semantics through LTO plugin. Risks/study notes: gated to default `cc` plus `-flto` support.
