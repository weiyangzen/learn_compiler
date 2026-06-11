# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMCTargetDesc.cpp

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMCTargetDesc.cpp`
Registers almost all RISC-V MC-layer components with LLVM’s `TargetRegistry`: asm info, object file info, instr/reg/subtarget info, asm backend, code emitter, inst printer, ELF/Mach-O streamers, target streamers, and instruction analysis. It also implements `updateCZceFeatureImplications`, which derives implied C/Zc feature relationships, and defines `RISCVMCInstrAnalysis`, a nontrivial decoder-side analysis that tracks simple register state (`AUIPC`), evaluates branches/jumps/returns/calls, and discovers PLT entries by pattern matching PLT stubs. Dependencies include all generated MC descriptors plus `RISCVELFStreamer`, `RISCVInstPrinter`, `RISCVMCObjectFileInfo`, and `TargetInfo`; integration role is the central MC bootstrap. Risks are feature-implication policy drift and hand-written instruction analysis logic that must stay aligned with encoding and ABI conventions.
