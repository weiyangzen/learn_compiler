# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsMCInstLower.h

Source group: `group-006537-e52be03ebd13`
Grouped report: `Docs/researches/groups/group-006537-e52be03ebd13_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsMCInstLower.h`
- Purpose: Declares the `MipsMCInstLower` utility used by the asm printer.
- Important symbols:
  - Members: `MCContext *Ctx`, `MipsAsmPrinter &AsmPrinter`
  - Public API: constructor, `Initialize`, `Lower`, `LowerOperand`
  - Private helpers: `LowerSymbolOperand`, `createSub`, and long-branch lowering helpers
- Dependencies/integration:
  - Pulls in Mips MC asm info plus machine operand support.
  - Sits between `MipsAsmPrinter` and MC-layer emission.
- Integration role:
  - Encapsulates all MachineInstr-to-MCInst lowering policy for Mips.
- Risks:
  - `Ctx` must be initialized before lowering.
- Study notes:
  - Header is thin; most backend policy is concentrated in the `.cpp`.
