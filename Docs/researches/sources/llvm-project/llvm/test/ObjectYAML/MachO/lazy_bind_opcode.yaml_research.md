# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/lazy_bind_opcode.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/lazy_bind_opcode.yaml`
Purpose: round-trip coverage for `LinkEditData.LazyBindOpcodes`. Important fields are `LC_DYLD_INFO_ONLY.lazy_bind_off/size`, repeated `BIND_OPCODE_*` records, `Imm`, `ULEBExtraData`, and symbol strings. Risk: opcode streams are stateful and offset-sensitive, so serializer/parser bugs tend to show up as ordering loss or malformed ULEB normalization.
