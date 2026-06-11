# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreMCInstLower.cpp

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreMCInstLower.cpp`
Lowers `MachineInstr` operands into `MCInst` operands for assembly/object emission. The important logic is in `LowerSymbolOperand`, which maps MBB/global/block/external/jump-table/constant-pool references to `MCSymbolRefExpr` plus optional positive offsets, and `LowerOperand`, which drops implicit registers and register masks. It depends on `AsmPrinter`, `MCContext`, `MCExpr`, and `MachineOperand`; this is the bridge from post-isel machine code to the MC layer. Risk/study note: symbol offsets are asserted non-negative, so any path that would require negative symbolic displacements is not supported here.
