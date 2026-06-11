# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/relocations_x86_64.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/relocations_x86_64.yaml`
Purpose: validate x86_64 Mach-O relocations across text, data, `__mod_init_func`, and `__compact_unwind`. Important symbols are extern `SIGNED`, `BRANCH`, and non-extern `UNSIGND` relocations plus realistic section contents. Study note: this is the simplest relocation sample for comparison against ARM/PPC variants.
