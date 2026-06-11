# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVAsmPrinter.cpp

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVAsmPrinter.cpp`
Machine-level asm printer bridging `MachineInstr` to MC/streamer output. It handles stackmaps/patchpoints/statepoints, emits compressed instructions when possible via `EmitToStreamer`, lowers many pseudos (generated and hand-written), inserts NTL hints, prints inline asm operands/memory operands, emits temporary `.option arch` deltas when a function subtarget differs from the module subtarget, emits ELF attributes and GNU property notes, expands HWASan and KCFI helpers, tags vector-call entries with `.variant_cc`, and lowers RVV pseudos to concrete MC instructions with operand surgery. Dependencies span nearly the whole backend/MC stack: `RISCVBaseInfo`, `RISCVELFStreamer`, `RISCVMatInt`, `RISCVTargetStreamer`, machine-function info, constant-pool support, HWASan metadata, and generated pseudo lowering. This is a dense integration point with many risks: feature mismatch between module and function subtargets, correctness of pseudo lowering and RVV operand stripping, and ABI-visible emission details such as attributes, note sections, and sanitizer helper stubs.
