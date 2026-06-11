# Research: sources/llvm-project/llvm/test/MC/RISCV/xqciac-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqciac-valid.s`
Purpose: positive encoding/disassembly coverage for Qualcomm load-store address calculation instructions, including compression patterns. Important symbols/config: `qc.c.muliadd`, `qc.muliadd`, `qc.shladd`, and alias/compression interplay with `sh1add/sh2add/sh3add` and `+zba`. Dependencies/integration: validates both direct custom mnemonics and pattern-based compression/aliasing behavior; risk/study note: especially useful for regression on custom instruction selection into compressed forms.
