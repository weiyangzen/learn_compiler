# Research: sources/llvm-project/llvm/test/MC/RISCV/zicfiss-valid.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/zicfiss-valid.s`
Purpose: positive encoding coverage for `sspopchk`, `sspush`, `ssrdp`, and `ssamoswap.{w,d}` variants. The comments encode an important dependency split: MOP-based instructions require `Zimop`, while `ssamoswap` still requires `Zicfiss` and `+a`; RV64 `.d` forms are gated by `.ifdef RV64`; integration role is feature-policy coverage, and the main risk is regressions in that non-obvious extension split.
