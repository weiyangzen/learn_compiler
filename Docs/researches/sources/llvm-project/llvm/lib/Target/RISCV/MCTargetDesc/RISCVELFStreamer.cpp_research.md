# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVELFStreamer.cpp

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVELFStreamer.cpp`
Provides ELF streamer behavior for attributes, ELF e_flags, variant calling convention markings, GNU property notes, and ISA-aware mapping symbols. `RISCVTargetELFStreamer` tracks ABI/features plus current/initial ISA string for `.option arch` state and emits `.riscv.attributes`; `RISCVELFStreamer` injects `$d` and ISA-qualified `$x<ISA>` mapping symbols on section/instruction/data transitions and preserves per-section state across `changeSection`. Dependencies include `RISCVAsmBackend`, `RISCVBaseInfo`, ELF section machinery, and `RISCVFeatures::parseFeatureBits`; integration-wise it sits between asm printer/parser directives and ELF object serialization. Study the reset/change-section logic carefully: correctness depends on deduplicating ISA mapping symbols without losing first-instruction coverage after resets or section switches.
