# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/relocation-type.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/relocation-type.yaml`
Purpose: validates relocation type printing under unknown versus known `e_machine` values. Important behavior is numeric hex emission for unknown machines and enum-name lookup for known machines, with unknown per-machine values still left numeric; risk is applying the wrong machine’s relocation table.
