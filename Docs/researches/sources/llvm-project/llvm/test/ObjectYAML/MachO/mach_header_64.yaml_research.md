# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/mach_header_64.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/mach_header_64.yaml`
Purpose: verify 64-bit Mach-O header round-trips with `reserved`. Important symbols are `magic` `0xFEEDFACF` and normalized zero-valued `reserved`. Together with the 32-bit header tests, it defines the header schema split.
