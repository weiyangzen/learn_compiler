# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/relocations_arm64.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/relocations_arm64.yaml`
Purpose: validate ARM64 Mach-O relocation encoding/decoding through both `llvm-objdump --reloc` and `obj2yaml`. Important symbols are section-local `relocations` arrays, extern vs section relocations, and ARM64 relocation types like `PAGE21`, `PAGOF12`, `BR26`, `UNSIGND`. Study note: this is the clearest visible specimen for ObjectYAML’s relocation record schema on modern Mach-O.
