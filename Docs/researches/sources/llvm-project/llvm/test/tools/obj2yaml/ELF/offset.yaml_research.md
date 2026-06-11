# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/offset.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/offset.yaml`
Purpose: large layout test for section `Offset` emission, expected-offset computation from headers/alignment/order, and special handling of `SHT_NOBITS` and program headers. Important fields are per-section `Offset`, `AddressAlign`, `SectionHeaderTable` reordering, and segment-aware first-section offset rules; risk is incorrect inferred-default offsets causing noisy YAML or hidden layout changes.
