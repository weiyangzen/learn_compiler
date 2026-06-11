# Research: sources/mold/test/plt-symbols.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/plt-symbols.sh`
Purpose: verifies linker emits local `$plt` symbols for shared-library PLT entries. Important symbols/config: DSO from object where `foo` calls undefined `bar`; symbol table must include local `bar$plt`. Dependencies/integration: symbol-table synthetic entry coverage. Risks/study notes: relevant to debuggers/profilers reading symbol tables.
