# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/bind_opcode.yaml

Source group: `group-006987-99fdb399e8c0`
Grouped report: `Docs/researches/groups/group-006987-99fdb399e8c0_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/bind_opcode.yaml`
Purpose: test structured decoding of Mach-O dyld bind opcodes from `LinkEditData.BindOpcodes`. Important symbols are opcode mnemonics, `Imm`, `Symbol`, and `ULEBExtraData`, with the sequence modeling dyld’s stateful bind program; integration is between `LC_DYLD_INFO_ONLY` offsets and the linkedit opcode stream. Risk/study note: ordering matters because later opcodes depend on previously established library/type/segment state.
