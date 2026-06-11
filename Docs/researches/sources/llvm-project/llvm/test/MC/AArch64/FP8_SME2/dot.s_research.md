# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/dot.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/dot.s`
Purpose: positive encoding/disassembly test for SME FP8 dot products into ZA. Important coverage includes `fdot` into `za.h` and `za.s`, vector-group sizes `vgx2`/`vgx4`, single-vector and vector-list sources, and indexed-lane forms plus `fvdot`/`fvdotb`/`fvdott` variants. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `+sme-f8f16,+sme-f8f32`. Risks/study notes: the same encoding may pretty-print with implied `vgx2`/`vgx4`; that normalization is part of the test.
