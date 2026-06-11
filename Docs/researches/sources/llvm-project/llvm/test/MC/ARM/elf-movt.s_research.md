# Research: sources/llvm-project/llvm/test/MC/ARM/elf-movt.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/elf-movt.s`
Purpose: comprehensive relocation test for `movw/movt` with `:lower16:`/`:upper16:` applied to GOT-relative, external symbol, and local expression operands in ARM and Thumb. Important symbols are `barf`, `.LPC0_2`, `extern_symbol`, `foo`, and `bar`; integration is relocation-kind selection (`*_PREL_NC`, `*_ABS_NC`, `*_MOVT_*`) plus assembly pretty-print normalization; risk is output-format sensitivity, but this is the key study file for ARM MOVW/MOVT relocations.
