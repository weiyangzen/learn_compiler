# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/sht-symtab-shndx.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/sht-symtab-shndx.yaml`
Purpose: checks `SHT_SYMTAB_SHNDX` generation and failure modes around `SHN_XINDEX`, including missing side-table warnings, preserved `SHN_XINDEX` encodings, malformed extended-index contents, custom `EntSize`, and the `Entries` vs `Content`/`Size` exclusivity rule. Integration is `yaml2obj` plus `llvm-readobj`/`llvm-readelf`; study notes: this test explicitly allows structurally broken binaries for coverage, while still enforcing YAML-side constraints like 16-bit symbol index limits and content-size bounds.
