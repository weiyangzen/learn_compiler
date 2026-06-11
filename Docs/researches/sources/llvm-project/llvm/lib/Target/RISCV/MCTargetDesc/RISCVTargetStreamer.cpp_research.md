# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVTargetStreamer.cpp

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVTargetStreamer.cpp`
Defines the base target-streamer behavior and the textual asm streamer implementation. The base class mostly stores derived state (`TargetABI`, `HasRVC`, `HasTSO`) and emits ELF target attributes through `emitTargetAttributes`, including stack alignment, ISA string via `RISCVFeatures::parseFeatureBits`, and optional atomic ABI attributes controlled by hidden `-riscv-abi-attributes`; the asm streamer prints `.option`, `.variant_cc`, and `.attribute` directives literally. Dependencies include `RISCVBaseInfo`, `RISCVISAInfo`, ELF section/attribute constants, and command-line flags. Risk centers on attribute emission policy: it is module/subtarget driven and intentionally not per-function precise.
