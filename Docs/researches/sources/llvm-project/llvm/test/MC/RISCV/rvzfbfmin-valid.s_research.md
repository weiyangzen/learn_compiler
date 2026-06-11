# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzfbfmin-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfbfmin-valid.s`
Purpose: validates legal `+zfbfmin` encodings and disassembly. Important symbols/config: `flh/fsh` boundary immediates, `%lo(2048)` relocation-form operands, `fmv.x.h`, `fmv.h.x`, and BF16 conversion ops `fcvt.s.bf16` / `fcvt.bf16.s` with optional rounding. Dependencies/integration: ties parser, encoder, relocation printing, and objdump decode together; risk/study note: memory and conversion coverage is solid, but extension interaction is only partially shown via `+f` in object runs.
