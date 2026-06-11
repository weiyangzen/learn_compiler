# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcibm-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcibm-invalid.s`
Large negative test for Qualcomm `Xqcibm` bit-manipulation instructions. It systematically covers register class exclusions (`x0`, sometimes `x31`), missing operands, immediate range validation, register-vs-immediate operand kind mismatches, and extension gating for scalar, register-indexed, and compressed forms like `qc.c.bexti`/`qc.c.extu`. Integration role is parser/operand-class validation coverage across a broad custom ISA surface. Risk: because the file is exhaustive and repetitive, small matcher changes can trigger many failures; study note: several ops distinguish destination restrictions from source restrictions, especially the `extd*` family excluding `t6/x31`.
