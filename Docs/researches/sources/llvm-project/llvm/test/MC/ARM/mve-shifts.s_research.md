# Research: sources/llvm-project/llvm/test/MC/ARM/mve-shifts.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mve-shifts.s`
Purpose: broad regression for vector shift, narrow, widen, insert, and carry-shift instructions: `vshlc`, `vmovl*`, `vshll*`, `vshr*`, `vrshr*`, `vqshr*`, `vqshlu*`, `vsri/vsli`, plus vector-by-vector shift families and predicated aliases. Dependencies/integration: it locks immediate ranges per lane width and many alias spellings (`b/t`, `tt/be`, predicated `t/e` suffixes), so the main risk area is off-by-one immediate validation and keeping width-specific diagnostics consistent across many related opcodes.
