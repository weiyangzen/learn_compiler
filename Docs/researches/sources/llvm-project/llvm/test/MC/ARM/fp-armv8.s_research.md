# Research: sources/llvm-project/llvm/test/MC/ARM/fp-armv8.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/fp-armv8.s`
Purpose: ARM-state counterpart to the previous file, checking ARMv8 FP ARM-mode encodings and conditional forms. Important configuration is `-triple armv8 -mattr=+fp-armv8 -show-encoding`; instruction families mirror the M-profile file but with ARM byte order and different legal operand examples such as high `d` registers. Integration role is ARM-mode encoding coverage for ARMv8 FP extensions; study note: comparing this with `fp-armv8-m.s` shows how identical semantics serialize differently across ISAs.
