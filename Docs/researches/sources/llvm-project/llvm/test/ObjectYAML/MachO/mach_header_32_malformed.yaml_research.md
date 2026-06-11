# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/mach_header_32_malformed.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/mach_header_32_malformed.yaml`
Purpose: negative test that a 32-bit Mach-O header rejects the 64-bit-only `reserved` key. Integration is purely parser validation through `yaml2obj` error text. Study note: this pins schema strictness rather than binary encoding.
