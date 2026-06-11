# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/DWARF/debug-gnu-pubtypes.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/DWARF/debug-gnu-pubtypes.yaml`
Purpose: parallel to `debug-gnu-pubnames.yaml`, but for `.debug_gnu_pubtypes`. Important symbols/config: same header fields, entries with required `Descriptor`, and the same conflict/override/error matrix. Integration role: keeps pubtypes schema behavior aligned with pubnames while using distinct section naming. Study note: this is effectively a sister test; differences are mostly payload bytes and section name.
