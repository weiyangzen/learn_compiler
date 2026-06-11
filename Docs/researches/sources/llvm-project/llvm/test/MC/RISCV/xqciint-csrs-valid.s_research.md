# Research: sources/llvm-project/llvm/test/MC/RISCV/xqciint-csrs-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqciint-csrs-valid.s`
Positive mapping test for the `xqciint` CSR namespace. For each CSR, it checks both symbolic and numeric forms assemble to the same encoding and disassemble back to the symbolic name, covering machine control, interrupt pending/enable, level, and watchpoint CSRs. Integration role is alias table and CSR decoder coverage. Risk: huge table means future renumbering requires synchronized updates everywhere; study note: the file doubles as a numeric CSR reference.
