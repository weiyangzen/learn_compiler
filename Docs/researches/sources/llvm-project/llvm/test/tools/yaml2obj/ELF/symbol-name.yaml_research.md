# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symbol-name.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symbol-name.yaml`
Purpose: exercises symbol names as either string-table content (`Name`) or direct `st_name` offsets (`StName`), including integer-looking names and the precedence rule when both are present. Integration uses relocations and `.strtab` dumps via `llvm-readobj`; key risk/study point is that `StName` controls the encoded offset, but `Name` can still populate `.strtab` for other references.
