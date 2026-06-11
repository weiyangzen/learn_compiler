# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/relocations_ppc_big_endian.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/relocations_ppc_big_endian.yaml`
Purpose: cover big-endian Mach-O emission plus PPC relocation decoding, including many scattered relocations and `IsLittleEndian: false`. Important symbols are PPC section flags, `__eh_frame` relocations, and PPC-specific relocation type numbers surfaced by `llvm-objdump`. Risk: endian bugs and architecture-specific relocation packing.
