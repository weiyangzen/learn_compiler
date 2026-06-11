# Research: sources/llvm-project/llvm/test/MC/RISCV/xqciac-invalid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqciac-invalid.s`
Purpose: negative coverage for Qualcomm address-calculation extension. Important symbols/config: operand-class errors excluding `x0`, arity failures, immediate range checks for compressed `qc.c.muliadd`, large immediate rejection for `qc.muliadd`, and `qc.shladd` shift-range checks, plus extension-gating diagnostics. Dependencies/integration: tests custom immediate/operand rules and dependency on `+xqciac`; risk/study note: `+zba` interaction is only in the valid file.
