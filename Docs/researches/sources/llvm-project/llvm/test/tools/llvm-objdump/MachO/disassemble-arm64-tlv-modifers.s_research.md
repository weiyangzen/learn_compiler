# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/disassemble-arm64-tlv-modifers.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/MachO/disassemble-arm64-tlv-modifers.s`
Purpose: verifies Mach-O AArch64 disassembly preserves TLV relocation modifiers (`@TLVPPAGE`, `@TLVPPAGEOFF`) and relocation dumps show matching relocation types. Key instructions are `adrp`, `ldr`, and `add` against `_var`. Integration role is relocation-aware operand pretty-printing; risk is that generic disassembly and Mach-O-specialized disassembly diverge.
