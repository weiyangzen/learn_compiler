# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsMCInstLower.cpp

Source group: `group-006537-e52be03ebd13`
Grouped report: `Docs/researches/groups/group-006537-e52be03ebd13_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsMCInstLower.cpp`
- Purpose: Lowers `MachineInstr` to `MCInst` for the Mips asm/emission pipeline.
- Important symbols:
  - `MipsMCInstLower::LowerSymbolOperand` converts symbolic machine operands into `MCExpr` trees with Mips-specific relocation/specifier wrappers.
  - `LowerOperand` handles registers, immediates, symbols, jump tables, constant pools, and skips implicit regs/register masks.
  - `createSub`, `lowerLongBranchLUi`, `lowerLongBranchADDiu`, `lowerLongBranch` implement special lowering for long-branch pseudos.
- Dependencies/integration:
  - Uses `MipsAsmPrinter`, `MipsBaseInfo`, `MipsMCAsmInfo`, `MCSpecifierExpr`, `MCSymbolRefExpr`, and `MCBinaryExpr`.
  - Consumes `MachineOperand` target flags from earlier codegen stages, especially relocation flags such as `MO_GOT`, `MO_ABS_HI`, TLS flags, and GP-relative forms.
- Integration role:
  - Final backend step before encoding/assembly printing for Mips machine instructions.
  - Preserves relocation semantics by translating target flags into Mips specifiers or GP-offset expressions.
  - Special-cases long-branch pseudos into real `LUi` / `ADDiu` / `DADDiu` MC instructions with either direct symbols or symbol differences.
- Risks:
  - Unknown target flags and unsupported operand kinds hit `llvm_unreachable` / `report_fatal_error`, so upstream invariants must hold.
  - `MO_JALR` intentionally returns an empty `MCOperand`; consumers must expect that omission.
  - Long-branch lowering is operand-count sensitive (`2/3/4` cases), so pseudo construction must match exactly.
- Study notes:
  - This file is the best place to trace how MIR relocation flags become emitted `%hi/%lo/%got/...` assembler expressions.
  - The long-branch helpers encode symbol-difference relocations, which are easy to miss when reading only higher-level codegen.
