# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrCrypto.td

Source group: `group-006587-dfc93624ce23`
Grouped report: `Docs/researches/groups/group-006587-dfc93624ce23_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrCrypto.td`
- Purpose: definitions for SPARC cryptographic extension instructions.
- Important symbols/configuration: helpers `FourOpImm` and `FourOp`; AES round/key-expansion ops, Camellia ops, `CRC32C`, DES ops, stateful `MD5/SHA1/SHA256/SHA512`, and big-number ops `MPMUL/MONTMUL/MONTSQR`. All are gated by `HasCrypto`.
- Dependencies: base encoding classes like `F3_3`/`F3_4`, `DFPRegs`, integer regs, and subtarget predicate `HasCrypto`.
- Integration role: defines machine instructions and their architectural register effects. Most entries have empty selection patterns here, so they likely surface through inline asm or other target-specific lowering not shown in this prompt.
- Risks: several instructions declare large implicit `Uses`/`Defs` sets, especially hash and Montgomery operations, so register pressure and scheduling hazards are explicit parts of the model. The no-operand hash instructions encode architectural fixed-register state rather than SSA-style explicit dataflow.
- Study notes: treat this as ISA modeling, not DAG lowering. To understand how frontends access these ops, look for intrinsics or pattern glue elsewhere in the backend.
