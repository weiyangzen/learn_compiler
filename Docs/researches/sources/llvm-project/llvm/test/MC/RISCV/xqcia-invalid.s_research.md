# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcia-invalid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcia-invalid.s`
Purpose: extensive negative operand and feature-gating coverage for Qualcomm uC arithmetic extension. Important symbols/config: rejects `x0` for required nonzero GPR operands, bad arity, out-of-range immediates for `qc.wrapi`, and absent-extension diagnostics across `qc.shlsat`, `shlusat`, `addsat`, `addusat`, `subsat`, `subusat`, `wrap`, `norm*`. Dependencies/integration: strong parser contract test for custom operand classes; risk/study note: distinguishes extension-disabled diagnostics from operand-class diagnostics.
