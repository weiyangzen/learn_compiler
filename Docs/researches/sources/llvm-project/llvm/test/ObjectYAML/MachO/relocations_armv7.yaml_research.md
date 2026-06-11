# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/relocations_armv7.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/relocations_armv7.yaml`
Purpose: validate 32-bit ARM/Thumb relocation handling, especially scattered relocations and paired `HALFDIF`/`PAIR` records. Important fields are `scattered: true`, mixed `length` values, and section-relative non-extern fixups. Risk: ARM relocation encoding is much less regular than x86_64/arm64, so pair ordering and value interpretation are fragile.
