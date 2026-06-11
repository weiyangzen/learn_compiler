# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/rebase_opcode.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/rebase_opcode.yaml`
Purpose: round-trip coverage for `LinkEditData.RebaseOpcodes`. Important symbols are `REBASE_OPCODE_SET_TYPE_IMM`, `REBASE_OPCODE_SET_SEGMENT_AND_OFFSET_ULEB`, `REBASE_OPCODE_DO_REBASE_ULEB_TIMES`, and `ExtraData`. It isolates rebase-stream parsing away from other dyld info sections.
