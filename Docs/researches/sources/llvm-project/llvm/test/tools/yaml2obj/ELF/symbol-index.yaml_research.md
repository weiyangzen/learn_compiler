# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symbol-index.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symbol-index.yaml`
Purpose: verifies direct control of ELF `st_shndx` using named constants and numeric values, including `SHN_ABS`, `SHN_COMMON`, `SHN_UNDEF`, ordinary section indexes, and out-of-range-but-encodable numeric indexes. Dependencies are `llvm-readelf -s`; study note: `yaml2obj` preserves the caller’s numeric index even if it does not refer to a real section, which is useful for malformed-object tests.
