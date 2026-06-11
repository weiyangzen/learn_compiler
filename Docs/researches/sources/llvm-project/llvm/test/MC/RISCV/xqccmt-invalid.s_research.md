# Research: sources/llvm-project/llvm/test/MC/RISCV/xqccmt-invalid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqccmt-invalid.s`
Purpose: negative immediate-range tests for Qualcomm compressed table-jump extension. Important symbols/config: `qc.cm.jt` must be `[0,31]`; `qc.cm.jalt` must be `[32,255]`. Dependencies/integration: very focused parser validation for compressed immediate domains; risk/study note: no feature-gating check in this file.
