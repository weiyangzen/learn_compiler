# Research: sources/llvm-project/llvm/test/MC/ARM/directive-unsupported.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-unsupported.s`
Purpose: ensures ARM-specific directives are rejected on unsupported object formats/targets (`thumbv7-windows`, `armv7-darwin`). Important directives include `.arch`, `.cpu`, `.fpu`, `.eabi_attribute`, `.object_arch`, `.tlsdescseq`, and `.fnstart`; integration is target-format gating of directive namespaces; risk is brittle to frontend policy changes.
