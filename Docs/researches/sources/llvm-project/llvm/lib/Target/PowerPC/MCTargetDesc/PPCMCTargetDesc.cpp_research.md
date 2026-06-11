# Research: sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCMCTargetDesc.cpp

Source group: `group-006545-ed8b09264df2`
Grouped report: `Docs/researches/groups/group-006545-ed8b09264df2_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCMCTargetDesc.cpp`
- Purpose: registers nearly all PowerPC MC-layer components: asm info, register/instruction/subtarget info, code emitter, asm backend, streamers, object-target streamers, printer, and instruction analysis.
- Important symbols: `PPC::stripRegisterPrefix` normalizes register spellings for assembly; `PPC::getRegNumForOperand` remaps VSX/Altivec register numbering by operand class; `createPPCMCAsmInfo`, `createPPCMCRegisterInfo`, and `createPPCMCSubtargetInfo` derive target-specific MC defaults; `LLVMInitializePowerPCTargetMC` wires everything into `TargetRegistry`.
- Dependencies: generated `PPCGenInstrInfo.inc`, `PPCGenSubtargetInfo.inc`, `PPCGenRegisterInfo.inc`; ELF/XCOFF streamer and writer classes; `Triple`; MC framework classes.
- Integration role: this is the central target-description bootstrap for all PPC variants (`ppc32`, `ppc32le`, `ppc64`, `ppc64le`), including format-specific target streamers for asm, ELF, XCOFF, and Mach-O.
- Risks: object-format behavior diverges significantly. ELF `.localentry` mutates `st_other` and may implicitly set ABI flags; XCOFF `.tc`/TLS handling is custom; Mach-O target streamer mostly rejects PPC-specific pseudo-ops with `llvm_unreachable`.
- Study notes: `PPCMCInstrAnalysis::evaluateBranch` assumes PC-relative operand is the last operand and computes `Target = Addr + Imm * Size`, so understanding operand typing in generated instruction descriptors matters.
