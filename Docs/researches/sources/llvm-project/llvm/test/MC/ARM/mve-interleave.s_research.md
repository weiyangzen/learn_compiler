# Research: sources/llvm-project/llvm/test/MC/ARM/mve-interleave.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mve-interleave.s`
Purpose: checks MVE interleaving/deinterleaving structured loads/stores (`vld2x`, `vld4x`, `vst2x`) for widths 8/16/32, writeback, base-register restrictions, and strict q-register list shapes. Important symbols are `vld20/21`, `vld40/41/42/43`, and matching store forms, plus many invalid list/range/addressing cases. Integration role is parser/encoder support for structured memory ops; risk is operand-shape validation because legality depends on both element width and contiguous q-register windows.
