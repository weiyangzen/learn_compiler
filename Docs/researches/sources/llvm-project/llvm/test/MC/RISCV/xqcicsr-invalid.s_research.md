# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcicsr-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcicsr-invalid.s`
Negative tests for `Xqcicsr` CSR helper instructions `qc.csrrwr` and `qc.csrrwri`. It checks missing operands, invalid zero-register sources where forbidden, immediate range `[0,31]` for the immediate form, and feature gating. Integration role is narrow but important CSR custom-instruction operand validation. Risk: small file means low redundancy; if new restrictions are added elsewhere this may not catch them. Study note: unlike generic CSR ops, these use custom mnemonic forms but still obey compact 5-bit immediate limits.
