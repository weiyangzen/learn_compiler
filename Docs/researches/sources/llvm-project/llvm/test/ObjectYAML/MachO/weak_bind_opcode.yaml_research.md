# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/weak_bind_opcode.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/weak_bind_opcode.yaml`
Purpose: round-trip coverage for `LinkEditData.WeakBindOpcodes`. Important symbols mirror bind-stream state changes: dylib ordinal, symbol selection, type, segment/offset ULEB, bind, done. Integration role: complements `lazy_bind_opcode.yaml` and `out_of_order_linkedit.yaml` by isolating weak-bind parsing.
