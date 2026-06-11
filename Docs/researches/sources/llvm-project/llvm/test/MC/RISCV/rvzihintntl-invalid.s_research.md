# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzihintntl-invalid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzihintntl-invalid.s`
Purpose: negative syntax tests for non-temporal locality hints `ntl.*`. Important config: no operands are allowed, and the file also verifies this even without `+zihintntl` because the hints are always available per psABI guidance. Dependencies/integration: mostly parser-shape validation rather than feature gating; risk/study note: behavior intentionally diverges from normal extension-controlled instructions.
