# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCTargetDesc.cpp

Source group: `group-006612-6502ec9a3c48`
Grouped report: `Docs/researches/groups/group-006612-6502ec9a3c48_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCTargetDesc.cpp`
Purpose: main X86 MC target-registration unit plus shared utility logic for subtargets, asm info creation, register mappings, instruction analysis, and register size conversions.

Important symbols/configuration:
- TableGen includes initialize register/instr/subtarget metadata.
- `X86_MC::ParseX86Triple` derives base feature strings (`+64bit-mode`, `+sse2`, `+x32`, etc.).
- `getDwarfRegFlavour`, `createX86MCSubtargetInfo`, `createX86MCInstrInfo`, `createX86MCRegisterInfo`, `createX86MCAsmInfo`, `createX86MCInstPrinter`, `createX86MCRelocationInfo`.
- `populateReservedIdentifiers` seeds Intel reserved words from `X86IntelInstPrinter::getRegisterName` plus keywords.
- `X86MCInstrAnalysis` implements super-register clearing analysis, PLT discovery, branch evaluation, RIP-relative memory address evaluation, LEA relocation offset extraction.
- `LLVMInitializeX86TargetMC` registers all MC components with `TargetRegistry`.
- `getX86SubSuperRegister` maps between register-size aliases, including high 8-bit regs and R8-R31 families.

Dependencies:
- Nearly every X86 MC component: printers, asm info, target streamers, register/instr/subtarget generated tables, CodeView, Triple/Host support.

Integration role:
- Glue layer for constructing the complete X86 MC backend and exposing shared helper utilities across parsing, printing, encoding, disassembly, and debug-info analysis.

Risks:
- Large static register mapping tables must stay aligned with CodeView and LLVM register enums.
- `getX86SubSuperRegister` is exhaustive and manually expanded; omissions would silently return `NoRegister`.
- Reserved-identifier policy depends on Intel printer spellings staying stable.

Study notes:
- This is the architectural entry point for the subset: target registration, platform selection, and shared analysis all converge here.
- `X86MCInstrAnalysis` is especially relevant for disassemblers and binary tools, not just assembly emission.
