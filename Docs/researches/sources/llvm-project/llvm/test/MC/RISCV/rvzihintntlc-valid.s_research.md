# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzihintntlc-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzihintntlc-valid.s`
Purpose: positive coverage for both regular and compressed `ntl` hints. Important symbols/config: `c.ntl.*` requires `C`, remains available without explicit `+zihintntl`, and has separate `CHECK-NO-C` diagnostics proving compressed forms fail without `C`. Dependencies/integration: mixes encoding, disassembly, psABI policy, and extension gating in one file; risk/study note: high-value regression for alias/feature interactions.
