# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsAsmPrinter.cpp

Source group: `group-006532-db02c5a3e180`
Grouped report: `Docs/researches/groups/group-006532-db02c5a3e180_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsAsmPrinter.cpp`
- Purpose: lowers LLVM MIPS `MachineInstr`s to GAS-style assembly / MC stream output, handling target directives, pseudo expansion, constant pools, inline asm quirks, MIPS16 FP stubs, jump tables, and XRay sleds.
- Important symbols/configuration: `runOnMachineFunction()` initializes `Subtarget`, `MipsFI`, constant pool pointer, and MIPS16 stub tracking. `emitInstruction()` is the main dispatcher: handles debug values, `CONSTPOOL_ENTRY`, patchable-function pseudos, JALR relocation hints, generated pseudo lowering, bundle traversal, and manual lowering of `PseudoReturn`/`PseudoIndirectBranch` families.
- Integration points: `emitPseudoIndirectBranch()` chooses the correct real branch opcode based on ISA/mode (`JALR64`, `JALR`, `JRC16_MMR6`, `JR_MM`, `JR`). `emitDirectiveRelocJalr()` emits linker optimization `.reloc` hints for indirect calls/returns/branches carrying `MO_JALR`. Printing helpers (`printOperand`, `printMemOperand`, `PrintAsmOperand`, `PrintAsmMemoryOperand`) implement target-specific asm syntax and relocation wrappers.
- Assembler/directive handling: emits ABI, `.module`, `.frame`, `.mask`/`.fmask`, `.set [no]mips16`, `[no]micromips`, `[no]reorder`, `[no]macro`, `[no]at`, and `.ent/.end`. `printSavedRegsBitmask()` computes save masks from `MachineFrameInfo`. Constant pools are emitted as data regions via `CONSTPOOL_ENTRY`.
- MIPS16-specific logic: `emitEndOfAsmFile()` synthesizes FP call stubs for entries accumulated in `MipsFI->StubsNeeded`. `EmitFPCallStub()` switches sections/modes, builds a hard-float helper, swaps GPR/FPR parameters/returns via `MTC1/MFC1`, calls the real symbol, and returns through `S2`.
- XRay: `EmitSled()` emits architecture-specific nop sleds and branch-over sequences, including 32-bit `ADDiu T9, T9, 0x34` adjustment, then records the sled.
- Risks: correctness is highly mode-sensitive (MIPS16, microMIPS, MIPS32r6, MIPS64r6). Pseudo rejection is intentionally relaxed in MIPS16 due to incomplete pseudo cleanup. Some features depend on external globals/options (`EmitJalrReloc`) and generated lowering (`MipsGenMCPseudoLowering.inc`). `PrintDebugValueComment()` is still TODO.
