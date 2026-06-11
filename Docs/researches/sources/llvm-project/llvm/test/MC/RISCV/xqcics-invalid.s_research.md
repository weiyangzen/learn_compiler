# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcics-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcics-invalid.s`
Negative tests for `Xqcics` conditional-select instructions, covering all register/immediate arrangement variants (`selecteqi`, `selectieq`, `selectieqi`, `selectiieq`, `selectiine`, `selectine`, `selectinei`, `selectnei`). It validates destination register class, exact operand counts, and repeated small signed immediate constraints `[-16,15]` on whichever operand positions are immediate. Integration role is custom select-family operand diagnostics. Risk: since the family differs mainly by operand ordering, this catches parser ambiguity more than encoding issues; study note: mnemonic morphology directly describes where immediates appear.
