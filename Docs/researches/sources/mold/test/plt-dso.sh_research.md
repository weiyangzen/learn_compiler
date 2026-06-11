# Research: sources/mold/test/plt-dso.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/plt-dso.sh`
Purpose: checks PLT/interposition behavior when a DSO calls another symbol that the executable overrides. Important symbols/config: DSO `hello()` calls `world()`, executable defines its own `world()`; runtime must print `Hello WORLD`. Dependencies/integration: classic symbol interposition across PLT entries. Risks/study notes: good dynamic-linking study example.
