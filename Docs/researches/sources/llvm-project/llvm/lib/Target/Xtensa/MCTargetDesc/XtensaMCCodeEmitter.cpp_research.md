# Research: sources/llvm-project/llvm/lib/Target/Xtensa/MCTargetDesc/XtensaMCCodeEmitter.cpp

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/MCTargetDesc/XtensaMCCodeEmitter.cpp`
Encodes Xtensa `MCInst` into instruction bits and attaches fixups for symbolic operands. Important logic includes `encodeInstruction`, generic register/immediate extraction in `getMachineOpValue`, target-specific encoders for branches/calls/loops/`L32R`, scaled memory operands, and many immediate-class encoders that map semantic values into instruction-field encodings. It depends on generated `XtensaGenMCCodeEmitter.inc`, fixup enums, register encodings, and MC context/fixup APIs, making it the assembly-side counterpart to the disassembler. Risks/study notes: big-endian is unsupported; raw expression operands are fatal unless a specialized helper handles them, so TableGen operand mappings must stay aligned with these helpers.
