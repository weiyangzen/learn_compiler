# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips64r6InstrInfo.td

Source group: `group-006532-db02c5a3e180`
Grouped report: `Docs/researches/groups/group-006532-db02c5a3e180_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips64r6InstrInfo.td`
- Purpose: MIPS64r6 extension layer on top of the r6 infrastructure, adding 64-bit-only encodings, descriptions, aliases, and selection patterns.
- Important symbols/configuration: new encodings such as `DALIGN_ENC`, `DAUI_ENC`, `DAHI/DATI`, `DBITSWAP`, `DCLO/DCLZ_R6`, `DDIV/DDIVU`, `DMOD/DMODU`, `DMUL*`, `LDPC`, `LWUPC`, `LLD_R6/SCD_R6`, and CRC64-sized ops. Decoder namespaces distinguish GP64, PTR64, and branch-zero decode cases.
- Integration role: reuses base description classes from `Mips32r6InstrInfo.td` (`ALIGN_DESC_BASE`, `DIVMOD_DESC_BASE`, `LL_R6_DESC_BASE`, `CMP_BC_DESC_BASE`, etc.) but binds them to `GPR64Opnd` and 64-bit-specific opcodes. It also adds 64-bit compact-branch patterns and i64 select lowering via `SELEQZ64`/`SELNEZ64`.
- Risks: mixed use of `ISA_MIPS64R6` and a few `ISA_MIPS32R6` tags on reused encodings means predicate correctness matters. The file handles i64 selects from both i64 and i32 comparisons by explicitly sign-extending i32 conditions (`SLL64_32`), which is subtle but necessary because upper bits of i32 values are undefined on MIPS64.
- Study notes: this file is best read as a delta against `Mips32r6InstrInfo.td` and `Mips64InstrInfo.td`: new encodings, wider register operands, and new 64-bit selection/compact-branch patterns.
