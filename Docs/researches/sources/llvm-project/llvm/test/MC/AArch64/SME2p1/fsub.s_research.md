# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fsub.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fsub.s`
Positive encode/decode coverage for `fsub`, accepted with either `+sme-f16f16` or `+sme-f8f16`. The file spans many register/immediate combinations for both `vgx2` and `vgx4`, plus canonical omission of explicit `vgx` in some source syntax while `CHECK-INST` prints it back. Integration role is regression coverage for subtract tile-update instructions alongside `fadd.s`.
