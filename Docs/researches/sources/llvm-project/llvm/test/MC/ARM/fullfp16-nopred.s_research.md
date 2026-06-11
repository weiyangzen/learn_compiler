# Research: sources/llvm-project/llvm/test/MC/ARM/fullfp16-nopred.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/fullfp16-nopred.s`
Purpose: checks that many scalar FullFP16 instructions are not ARM-predicable even when the feature exists. Important configuration is `+fullfp16` in ARM and Thumb with implicit IT enabled for Thumb; symbols append condition codes to arithmetic, comparisons, loads/stores, and moves, all expected to fail with “instruction is not predicable”. Integration role is predicability metadata validation; risk is that adding implicit IT support to a mnemonic accidentally masks a non-predicable instruction class.
