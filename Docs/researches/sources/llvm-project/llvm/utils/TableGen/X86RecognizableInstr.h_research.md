# Research: sources/llvm-project/llvm/utils/TableGen/X86RecognizableInstr.h

Source group: `group-007285-6bc757bb6d76`
Grouped report: `Docs/researches/groups/group-007285-6bc757bb6d76_research.md`

## `sources/llvm-project/llvm/utils/TableGen/X86RecognizableInstr.h`
Declares the recognizable-instruction interface used by the X86 disassembler emitter and provides the local `X86Local` enum clone plus `X86_INSTR_MRM_MAPPING`. This header is the shared contract for field extraction, operand/type translation, decode-path emission, and small helpers like `byteFromBitsInit()`.

Key dependency points are `Common/CodeGenInstruction.h` and `X86DisassemblerDecoderCommon.h`, which supply the source record model and emitted decoder enums/types. The main maintenance risk is enum-value skew: `X86Local` intentionally duplicates generated X86 constants, so cpp switch logic depends on these numbers staying synchronized.
