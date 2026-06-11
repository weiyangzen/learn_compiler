# Research: sources/mold/test/linker-script4.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/linker-script4.sh`
Purpose: checks a `VERSION { ... }` linker script provided as an input file creates expected version definitions. Important symbols/config: script names `ver_x`; shared object version info must show index 2 with name `ver_x`. Dependencies/integration: script-as-input versioning path. Risks/study notes: minimal symbol content; version-node creation is the target.
