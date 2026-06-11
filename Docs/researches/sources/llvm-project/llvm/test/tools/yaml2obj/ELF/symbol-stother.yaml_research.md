# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symbol-stother.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symbol-stother.yaml`
Purpose: validates `Other`/`st_other` parsing, machine-specific `STO_*` acceptance, mixed named and numeric bit composition, and rejection of flags from the wrong architecture. Integration uses `llvm-readobj --symbols`; study notes: `yaml2obj` machine-gates symbolic `STO_*` names but still allows arbitrary final byte values via numeric composition.
