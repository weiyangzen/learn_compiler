# Research: sources/llvm-project/llvm/lib/Target/SystemZ/Disassembler/SystemZDisassembler.cpp

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/Disassembler/SystemZDisassembler.cpp`
Purpose: decodes raw SystemZ instruction bytes into `MCInst`s, including registers, immediates, PC-relative operands, and symbolic branch targets.

Important symbols/configuration: `SystemZDisassembler` chooses instruction size from the top two bits of byte 0 and dispatches into generated decoder tables (`DecoderTable16/32/48`). Helper decoders map register-class indices via `SystemZMC::*Regs`, sign/zero-extend immediates, convert length fields, and resolve PC-relative doubleword-scaled branches via `tryAddingSymbolicOperand`.

Dependencies/integration: depends on generated disassembler tables, `MCDecoderOps`, target-register tables, and symbolic-disassembly callbacks from `MCDisassembler`. The operand decoder names must match generated table references.

Risks: SystemZ’s variable instruction lengths and scaled PC-relative fields make off-by-size/offset errors high impact. Some register decoders treat register 0 specially for address operands, so mismatched use of `IsAddr` would change semantics. Decoder coverage is only as good as the generated tables plus these helpers.

Study notes: the key architectural point is the 2/4/6-byte instruction-size split based on opcode prefix bits. The rest is mostly typed field decoding.
