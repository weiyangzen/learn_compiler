# Research: sources/llvm-project/llvm/test/MC/ARM/diagnostics.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/diagnostics.s`
Purpose: broad regression suite for ARM assembler diagnostics across shifts, immediates, predication, special registers, v8-only ops, coprocessor rules, load/store hazards, and many parser corner cases. It depends on `llvm-mc` under `armv7` and `armv8` plus dense `FileCheck` location checks, integrating parser, semantic validation, and target-feature policy; main risk is extreme brittleness to diagnostic wording/order, though it is high-value study material for the MC error surface.
