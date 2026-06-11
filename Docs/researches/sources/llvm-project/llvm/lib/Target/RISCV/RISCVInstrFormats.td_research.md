# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrFormats.td

Source group: `group-006565-d82b6f9f487e`
Grouped report: `Docs/researches/groups/group-006565-d82b6f9f487e_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrFormats.td`
- Purpose: base TableGen schema for RISC-V instruction encodings, pseudo instructions, opcode lookup tables, and TSFlags metadata shared across the backend.
- Important symbols: `InstFormat` enum records, `RISCVOpcode` table plus `lookupRISCVOpcodeByName`/`lookupRISCVOpcodeByValue`, `RISCVVConstraint`, `EltDeps`, `EEW`, `AltFmtType`, `RVInstCommon`, `RVInst`/`RVInst48`/`RVInst64`, `Pseudo*` classes, and core format templates (`RVInstR`, `RVInstI`, `RVInstS`, `RVInstB`, `RVInstU`, `RVInstJ`).
- Configuration surface: `RVInstCommon` packs many backend-critical flags into `TSFlags`, including vector overlap rules, SEW/VL/policy operands, rounding-mode presence, VXRM use, element dependence, EEW, altfmt, and XSfmmbase fields (`HasTWidenOp`, `HasTmOp`, `HasTkOp`).
- Dependencies: comments note required sync with `RISCVBaseInfo.h`; lookup tables feed code emitter/decoder support; TSFlags are consumed by machine passes such as `RISCVInsertReadWriteCSR`, `RISCVInsertWriteVXRM`, and `RISCVInsertVSETVLI`.
- Integration role: this file is foundational backend metadata. It defines how instruction records map to encodings and how analysis/transformation passes discover semantic properties from descriptors rather than hardcoding opcode lists everywhere.
- Risks: TSFlags bit layout is a fragile cross-file ABI inside the backend. Any bit repurposing or encoding mismatch with C++ consumers can silently break codegen passes. The format templates also define `.insn` directive encodings, so assembler-facing behavior depends on them.
- Study notes: this file is best read as infrastructure, not as concrete instruction definitions. The highest-value part is `RVInstCommon`: most C++ passes in this subset query exactly the flags defined there.
