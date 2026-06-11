# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcilb-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcilb-invalid.s`
Negative coverage for Qualcomm long-branch instructions `qc.e.j` and `qc.e.jal`. It checks missing operands, huge signed-offset range/alignment validation, extension gating, and rejection of `@plt` syntax, implying the custom jump relocation path does not accept standard PLT operand spelling. Integration role is parser/feature diagnostics for the extension. Risk: only a few cases are sampled, so relocation syntax policy is tested sparsely. Study note: allowed range is effectively full 32-bit signed even-address space.
