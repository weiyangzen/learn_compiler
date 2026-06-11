# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsMSAInstrFormats.td

Source group: `group-006537-e52be03ebd13`
Grouped report: `Docs/researches/groups/group-006537-e52be03ebd13_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsMSAInstrFormats.td`
- Purpose: TableGen encoding-format library for MIPS MSA instructions.
- Important symbols/configuration:
  - Base classes:
    - `MSAInst`, `MSACBranch`, `MSASpecial`, `MSAPseudo`
  - Format classes encode reusable bit layouts for families of instructions:
    - bit-immediate formats (`MSA_BIT_*_FMT`)
    - 2-register / 3-register / FP variants (`MSA_2R_FMT`, `MSA_3R_FMT`, `MSA_3RF_FMT`)
    - element-indexed formats (`MSA_ELM_*`)
    - immediate formats (`MSA_I5_FMT`, `MSA_I8_FMT`, `MSA_I10_FMT`, `MSA_MI10_FMT`)
    - vector memory and branch formats (`MSA_VEC_FMT`, `MSA_CBRANCH_*`)
    - `SPECIAL_LSA_FMT` / `SPECIAL_DLSA_FMT`
  - `MSAPseudo` enforces `HasStdEnc` and `HasMSA` predicates for pseudo instructions.
- Dependencies/integration:
  - Extends generic Mips TableGen bases like `MipsInst` and `MipsPseudo`.
  - Used by higher-level MSA instruction definitions in `MipsMSAInstrInfo.td`.
- Integration role:
  - Centralizes raw instruction bitfield layout so concrete MSA ops only need to specify opcode fragments and operands.
  - Important for assembler/disassembler/encoder consistency.
- Risks:
  - Encoding classes are very compact; a single bitfield mistake would affect whole instruction families.
  - Several classes differ only subtly by element width or operand packing, so reuse must be exact.
- Study notes:
  - This file is encoding-only: no semantic patterns, just shared binary layouts.
  - The `df` fields and specialized element formats explain how one semantic family fans out into `.b/.h/.w/.d` encodings.
