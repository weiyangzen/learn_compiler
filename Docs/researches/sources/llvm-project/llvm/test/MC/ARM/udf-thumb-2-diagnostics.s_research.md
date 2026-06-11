# Research: sources/llvm-project/llvm/test/MC/ARM/udf-thumb-2-diagnostics.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/udf-thumb-2-diagnostics.s`
Purpose: negative Thumb2 tests for `udf`, including illegal predication, narrow immediate overflow (`#256`), and wide immediate overflow on `udf.w`. Important distinction is that matcher reports both arm-mode and immediate-range near misses for plain `udf #256`. Integration role is diagnostic differentiation between 16-bit and 32-bit forms.
