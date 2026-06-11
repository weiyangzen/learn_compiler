# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreMCInstLower.h

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreMCInstLower.h`
Declares the small lowering utility used by the XCore asm printer path. Important members are the stored `MCContext *Ctx`, `AsmPrinter &Printer`, and helpers `Lower`, `LowerOperand`, and private `LowerSymbolOperand`. It depends on MC forward declarations and `MachineOperand::MachineOperandType`, and exists purely as an adapter between machine instructions and MC instructions. Study note: the interface is intentionally narrow, which makes it easy to audit all supported operand kinds.
