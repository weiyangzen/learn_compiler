# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzfbfmin-aliases-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfbfmin-aliases-valid.s`
Purpose: checks that `flh`/`fsh` aliases print identically under `+zfbfmin`. Important config: both alias and no-alias modes, RV32/RV64, and object/disassembly round-trips with `--no-print-imm-hex`. Integration role: minimal alias smoke test for BF16 memory ops; risk/study note: very narrow coverage, only zero-offset forms.
