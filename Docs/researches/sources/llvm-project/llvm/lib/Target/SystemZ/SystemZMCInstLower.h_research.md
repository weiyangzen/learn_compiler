# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMCInstLower.h

Source group: `group-006594-f50b421fe310`
Grouped report: `Docs/researches/groups/group-006594-f50b421fe310_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMCInstLower.h`
Purpose: Declaration of the SystemZ MC lowering helper used by the asm printer.

Important symbols/configuration:
- Class `SystemZMCInstLower` stores `MCContext &Ctx` and `SystemZAsmPrinter &AsmPrinter`.
- Public API:
  - `lower(const MachineInstr*, MCInst&)`
  - `lowerOperand(const MachineOperand&)`
  - `getExpr(const MachineOperand&, SystemZ::Specifier)`

Dependencies/integration role:
- Includes `SystemZMCAsmInfo.h` for `SystemZ::Specifier`.
- Forward-declares MC/Machine/AsmPrinter types to keep compile dependencies light.
- Shared utility layer for final emission; header is intentionally narrow.

Risks:
- Interface assumes all symbolic lowering cases can be expressed via `SystemZ::Specifier`; if relocation complexity grows, this API may need expansion.
- `lowerOperand` returns by value while `getExpr` returns arena-owned `MCExpr*`; lifetime depends on `MCContext`.

Study notes:
- Read together with the `.cpp`; the header mainly shows the intended layering boundary.
