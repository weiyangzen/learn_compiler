# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arm-thumb-alignment.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arm-thumb-alignment.s`
Purpose: checks section/function alignment and symbol state when switching between ARM and Thumb code. Important symbols are `aligned_thumb`, `thumb_to_arm`, `unaligned_arm_to_thumb`, and section-local `$t/$a/$d` markers plus alignment expectations on `.text`, `.arm_aligned`, and `.thumb_aligned`; integration is code-mode-aware fragment alignment and ELF symbol tagging; risk is object-layout sensitivity.
