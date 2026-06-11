# Research: sources/llvm-project/llvm/test/MC/RISCV/xqciint-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqciint-invalid.s`
Negative operand and feature-gating coverage for Qualcomm interrupt-control instructions such as `qc.setinti`, `qc.clrinti`, compressed enable/disable variants, enter/leave instructions, and custom returns. It checks immediate ranges `[0,1023]`, zero-free GPR requirements for certain compressed forms, operand-count errors, and “no operands allowed” validation for control instructions like `qc.c.mret`. Integration role is parser diagnostics for the non-CSR half of `xqciint`. Risk: several checks use generic “invalid operand” rather than more specific reasons, so they are somewhat less precise; study note: this extension mixes immediate-based interrupt IDs with pure control-hint opcodes.
