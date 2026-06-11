# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZk.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZk.td`
- Purpose: implements scalar cryptography extension families under `Zk` (`Zknd`, `Zkne`, `Zknh`, `Zksed`, `Zksh`) with both ISA defs and ISel patterns.
- Important symbols/configuration: custom SDNodes for SHA-256/SM3/SM4/AES helpers; operands `rnum` and `byteselect`; templates `RVKByteSelect` and `RVKUnary_rnum`; instruction sets for AES32/64, SHA256/512, SM3, SM4, and AES key schedule ops.
- Dependencies: relies on standard ALU/unary templates and target intrinsics like `int_riscv_aes64ds`, `int_riscv_sha512sum0`, etc.; strongly split by RV32 vs RV64 predicates.
- Integration role: maps LLVM intrinsics and custom DAG nodes directly to scalar crypto instructions, including byte-select encoded ternary AES/SM4 forms.
- Risks: byte-select and rnum operands carry constrained immediate domains; RV32/RV64 feature partitioning is dense and could silently mis-select if predicates drift.
- Study notes: instruction defs and patterns align closely one-to-one here; this file is comparatively easy to audit.
