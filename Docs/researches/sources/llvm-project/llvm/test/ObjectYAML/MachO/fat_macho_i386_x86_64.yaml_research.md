# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/fat_macho_i386_x86_64.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/fat_macho_i386_x86_64.yaml`
Purpose: round-trip and validation coverage for `!fat-mach-o` YAML. It exercises `FatHeader`, `FatArchs`, per-slice `FileHeader`, and the constraint that `Slices` cannot outnumber `FatArchs`. Integration is `yaml2obj -> obj2yaml -> FileCheck`; risk area is header/slice count mismatches and normalization of hex formatting in regenerated YAML.
