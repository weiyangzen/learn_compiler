# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzfhmin-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfhmin-valid.s`
Purpose: validates legal `+zfhmin,+d` encodings. Important symbols/config: `flh/fsh`, `%lo` reloc-like immediates, moves between half and integer regs, and conversion set `fcvt.s.h`, `fcvt.h.s`, `fcvt.d.h`, `fcvt.h.d` with optional rounding where allowed. Dependencies/integration: confirms minimal half extension plus `D` interaction on RV32/RV64; risk/study note: arithmetic beyond conversions is intentionally absent.
