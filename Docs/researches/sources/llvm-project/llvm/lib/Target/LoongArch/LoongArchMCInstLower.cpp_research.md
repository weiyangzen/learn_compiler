# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchMCInstLower.cpp

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchMCInstLower.cpp`
Purpose: lowers `MachineInstr`/`MachineOperand` into MC-layer `MCInst`/`MCOperand` for assembly and object emission.
Important symbols/configuration: `lowerSymbolOperand` maps `LoongArchII` target flags to ELF relocation kinds or `LoongArchMCExpr` variants; `lowerLoongArchMachineOperandToMCOperand` handles register, immediate, CPI, GA, MBB, extern, block-address, JTI, and raw `MCSymbol`.
Dependencies: `AsmPrinter`, `MCContext`, `MCSymbolRefExpr`, `MCBinaryExpr`, `ELF` reloc constants, and `LoongArchII::{getDirectFlags,hasRelaxFlag}`.
Integration role: this is the last target-specific translation step before emission; it preserves relocation semantics and offset addends encoded on machine operands.
Risks: unknown target flags hit `llvm_unreachable`; missing a new `MO_*` flag here would break emission. Offset addition is skipped for JTI/MBB operands by design, so operand-type assumptions matter.
Study notes: the switch in `lowerSymbolOperand` is the relocation vocabulary for the backend; compare it with assembler fixup handling in `LoongArchAsmBackend.cpp`.
