# Research: sources/llvm-project/llvm/test/MC/ARM/directive-fpu.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-fpu.s`
Purpose: raw-section test for `.fpu neon` producing expected `.ARM.attribute` bytes. Important bytes include `0A03` and `0C01`, corresponding to FP and SIMD attributes; integration is low-level attribute encoding; risk is raw-byte brittleness.
