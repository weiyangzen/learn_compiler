# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-toggle.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-toggle.s`
Purpose: regression test that re-enabling `idiv` on a target already built with `-mattr hwdiv` does not break assembly. Important sequence is `udiv` before and after `.arch_extension idiv`; integration is idempotent feature toggling over command-line defaults; risk is no output assertion beyond successful assembly.
