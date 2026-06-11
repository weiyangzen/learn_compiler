# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symbols-binding-order.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symbols-binding-order.yaml`
Purpose: verifies `yaml2obj` allows local symbols after globals in `.symtab` and `.dynsym`, even though that yields broken or unusual ordering. Integration is `llvm-readelf --symbols`; study point: the tool intentionally prioritizes faithful emission over semantic repair.
