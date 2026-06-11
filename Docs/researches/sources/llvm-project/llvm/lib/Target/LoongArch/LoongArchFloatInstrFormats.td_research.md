# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchFloatInstrFormats.td

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchFloatInstrFormats.td`
Shared format/template library for floating-point instruction definitions. It defines mnemonic normalization (`deriveFPInsnMnemonic`), low-level encodings (`FPFmt2R`, `FPFmt3R`, `FPFmtFCMP`, `FPFmtBR`, `FPFmtMOV`, etc.), and higher-level reusable instruction classes (`FP_ALU_*`, `FP_CMP`, `FP_CONV`, `FP_LOAD_*`, `FP_STORE_*`, `SET_CFR`). Integration role is foundational: the float32/float64 `.td` files build almost all FP op definitions on top of this, so mistakes here would broadly affect encoding, asm spelling, and pattern generation.
