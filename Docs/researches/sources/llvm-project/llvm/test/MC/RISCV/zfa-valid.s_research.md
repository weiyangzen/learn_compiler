# Research: sources/llvm-project/llvm/test/MC/RISCV/zfa-valid.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/zfa-valid.s`
Purpose: exhaustive positive/negative MC test for RISC-V `Zfa` floating-point instructions across RV32/RV64. It covers `fli.{s,d,h,q}` literal loading with canonical decimal/hex spellings plus `min/inf/nan`, `fminm/fmaxm`, `fround/froundnx` with rounding-mode defaults and overrides, `fcvtmod.w.d`, and quiet-compare mnemonics (`fltq/fleq` plus `fgtq/fgeq` aliases); dependencies are `llvm-mc`, `llvm-objdump`, `FileCheck`, and `-mattr=+zfa,+q,+zfh`; integration role is assembler/disassembler/encoding stability, with main risk being the huge duplicated matrix hiding regressions in canonical printing or extension gating.
