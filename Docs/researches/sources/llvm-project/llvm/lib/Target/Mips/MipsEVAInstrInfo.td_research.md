# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsEVAInstrInfo.td

Source group: `group-006534-5db26569cb3c`
Grouped report: `Docs/researches/groups/group-006534-5db26569cb3c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsEVAInstrInfo.td`
- Purpose: maps EVA encodings to actual instruction definitions, asm strings, decoder hooks, operand lists, and feature predicates.
- Important symbols/config: `_ENC` classes bind to `MipsEVAInstrFormats.td`; descriptor bases such as `LOAD_EVA_DESC_BASE`, `STORE_EVA_DESC_BASE`, `LLE_DESC_BASE`, `CACHEE_DESC_BASE` set `AsmString`, `DecoderMethod` (`DecodeMemEVA`, `DecodeCacheeOp_CacheOpR6`), memory flags, and operand constraints; `CACHEE/PREFE` explicitly reuse the encoding’s `rt` field as a cache hint.
- Dependencies/integration/risks: final `def`s are guarded by `NotInMicroMips`, ISA predicates (`ISA_MIPS32R2`, `ISA_MIPS32R2_NOT_32R6_64R6`), and `ASE_EVA`. No selection `Pattern`s are provided, so visible support is primarily MC/asm/decoder-level rather than IR pattern lowering; left/right loads also rely on tied operand constraints (`$src = $rt`), which is easy to miss when debugging register allocation or asm parsing.
