# Research: sources/mold/test/version.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version.sh`
Purpose: tests version-reporting CLI flags `-v`, `--version`, `-V`, and driver `-Wl,--version/-v`. Important symbols/config: outputs must mention mold and supported emulations like `elf_x86_64`, while `--v` should not be treated as unknown. Dependencies/integration: user-facing version/compatibility reporting. Risks/study notes: mixes direct linker and compiler-driver behaviors.
