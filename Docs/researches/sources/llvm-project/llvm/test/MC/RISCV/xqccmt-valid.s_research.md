# Research: sources/llvm-project/llvm/test/MC/RISCV/xqccmt-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqccmt-valid.s`
Purpose: positive and no-extension-gated coverage for Qualcomm 16-bit table jumps. Important symbols/config: `qc.cm.jt` at bounds `0/1/31`, `qc.cm.jalt` at bounds `32/255`, and `CHECK-NO-EXT` diagnostics when the extension is absent. Dependencies/integration: exercises compressed encoding/printer behavior with explicit `--mattr=-c,+experimental-xqccmt` disassembly settings; risk/study note: strong boundary-value coverage.
