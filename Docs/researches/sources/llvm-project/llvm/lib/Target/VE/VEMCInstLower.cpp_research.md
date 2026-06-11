# Research: sources/llvm-project/llvm/lib/Target/VE/VEMCInstLower.cpp

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEMCInstLower.cpp`
- Purpose: lowers `MachineInstr` operands into `MCInst` operands for VE asm/object emission.
- Important symbols/configuration: `LowerSymbolOperand` wraps symbols in `MCSpecifierExpr` using `VE::Specifier` from `MachineOperand` target flags and conditionally adds offsets; `LowerOperand` handles register, immediates, globals, externals, JTIs, MBBs, etc.; `LowerVEMachineInstrToMCInst` copies opcode then appends valid lowered operands.
- Dependencies/integration: depends on `AsmPrinter`, `MCSymbolRefExpr`, `MCBinaryExpr`, `MCConstantExpr`, `MCSpecifierExpr`, and VE target flags. This is the bridge from MI-level VE codegen to MC-layer emission.
- Risks/study notes: unsupported operand kinds hard-fail via `report_fatal_error`; implicit registers and register masks are silently dropped; symbol-offset logic explicitly skips JTI/MBB offsets, so relocation behavior is centralized here.
