# Research: sources/llvm-project/llvm/test/MC/RISCV/zfa-half-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/zfa-half-invalid.s`
Negative feature test for Zfa half-precision instructions when `Zfh` is absent. It mirrors the double-invalid structure for `.h` forms of `fminm`, `fmaxm`, `fround`, `froundnx`, `fltq`, and `fleq`. Integration role is half-precision feature gating coverage. Risk: same structural limitation as the double file. Study note: the paired invalid files make explicit that Zfa adds operations but still depends on the underlying FP-format extension.
