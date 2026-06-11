# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCMCInstLower.cpp

Source group: `group-006555-23b6f09740f9`
Grouped report: `Docs/researches/groups/group-006555-23b6f09740f9_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMCInstLower.cpp`
- Purpose: lowers `MachineInstr`/`MachineOperand` into `MCInst`/`MCOperand` for PPC assembly/object emission.
- Important symbols:
  - `GetSymbolFromOperand` resolves globals and external symbols through `AsmPrinter`/mangler.
  - `GetSymbolRef` applies PPC relocation/specifier logic from `MachineOperand` target flags, TLS model, subtarget PC-relative mode, PIC adjustments, and `ha16/lo16`.
  - Public entry points: `LowerPPCMachineInstrToMCInst` and `LowerPPCMachineOperandToMCOperand`.
- Dependencies:
  - Uses `AsmPrinter`, `MachineFunction`, `PPCFunctionInfo`, `PPCSubtarget`, `TargetMachine`, `MCExpr` builders, and TLS model queries.
  - Consumes many PPCII target flags to choose `PPCMCExpr::Specifier`.
- Integration role: final bridge from machine codegen to MC layer, so relocation correctness, call form, TLS lowering, and assembler syntax all depend on this file.
- Risks:
  - Symbol-ref construction is dense and flag-driven; bad target-flag combinations would silently produce wrong reloc expressions.
  - PC-relative and AIX TLS cases have special branches that are easy to regress.
  - Implicit registers and register masks are intentionally dropped from MC output.
- Study notes:
  - Secure PLT + PIC + BigPIC adds `32768` to PLT references.
  - `MO_PIC_*` forms subtract the function PIC base symbol.
  - DMR row pseudo-registers are remapped to containing `DMR` registers.
