# Research: sources/llvm-project/llvm/test/MC/ARM/directive-tlsdescseq.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-tlsdescseq.s`
Purpose: positive test for `.tlsdescseq variable` generating `R_ARM_TLS_DESCSEQ` relocations and a final `R_ARM_TLS_GOTDESC`. Important symbols are labels `1:`/`2:`, repeated `.tlsdescseq variable`, and `.word variable(tlsdesc) + (. - 1b)`; integration is ABI-specific relocation emission for TLS descriptor call sequences; risk is tight coupling to relocation ordering.
