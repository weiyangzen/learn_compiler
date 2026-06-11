# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fcvt.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fcvt.s`
Positive MC test for `fcvt {zX.s,zY.s}, zN.h` under `+sme-f16f16`. It is small but hits canonical formatting, exact encodings, feature-required errors, unknown disassembly when `-sme2p1`, and round-trip disassembly from raw encodings. Integration role is narrow opcode coverage for the widening convert form.
