# Research: sources/mold/test/lto-no-plugin.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/lto-no-plugin.sh`
Purpose: verifies direct mold invocation without an LTO plugin reports inability to handle bitcode cleanly. Important symbols/config: one normal object and one Clang LTO object; error must mention `unable to handle this LTO object file`. Dependencies/integration: explicit negative case for plugin-less usage. Risks/study notes: good diagnostic contract.
