# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips32r6InstrFormats.td

Source group: `group-006532-db02c5a3e180`
Grouped report: `Docs/researches/groups/group-006532-db02c5a3e180_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips32r6InstrFormats.td`
- Purpose: shared TableGen encoding-format library for MIPS32r6/MIPS64r6 instructions.
- Important symbols/configuration: `MipsR62MicroMipsR6` defines an `InstrMapping` between standard and microMIPS r6 encodings keyed by `BaseOpcode`/`Arch`. `MipsR6Arch` and `MipsR6Inst` attach architecture metadata, decoder namespace (`Mips32r6_64r6`), and standard-encoding predicate.
- Encoding primitives: defines opcode field wrapper classes (`OPGROUP`, `OPCODE2/3/5/6`, `FIELD_FMT`, `FIELD_CMP_COND`, `FIELD_CMP_FORMAT`) and many format classes such as `AUI_FM`, `PCREL16/18/19_FM`, `SPECIAL*_FM`, compact-branch formats, `COP1_*`, `COP2LDST_FM`, `REGIMM_FM`, `JR_HB_R6_FM`, `SIGRIE_FM`.
- Dependencies/integration: included by `Mips32r6InstrInfo.td` and `Mips64r6InstrInfo.td`; decoder method names like `DecodeSpecial3LlSc`, `DecodeCRC`, `DecodeCacheeOp_CacheOpR6`, and ambiguous-namespace helpers connect to hand-written decoder logic elsewhere.
- Risks: several encodings are intentionally ambiguous and rely on explicit disambiguation classes (`DecodeDisambiguates`, `DecodeDisambiguatedBy`) plus value constraints noted in comments. Incorrect row/column metadata or decoder namespaces would break cross-ISA mapping and disassembly.
