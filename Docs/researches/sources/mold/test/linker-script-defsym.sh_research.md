# Research: sources/mold/test/linker-script-defsym.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/linker-script-defsym.sh`
Purpose: tests simple linker-script symbol assignment (`bar = foo;`) in a shared object. Important symbols/config: `foo()` returns `42`, script aliases `bar`, consumer calls `bar()`. Dependencies/integration: linker script as input file, not only via `-T`. Risks/study notes: confirms script-defined aliases are callable function symbols.
