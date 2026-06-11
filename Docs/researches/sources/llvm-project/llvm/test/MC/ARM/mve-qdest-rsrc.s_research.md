# Research: sources/llvm-project/llvm/test/MC/ARM/mve-qdest-rsrc.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mve-qdest-rsrc.s`
Purpose: covers vector-destination/scalar-source MVE forms: arithmetic with replicated GPR input, scalar-controlled shifts, multiply-accumulate variants, scalar-to-vector duplication patterns (`viwdup/vdwdup/vidup/vddup`), `vctp.*`, and predicated aliases. Dependencies/integration: this is a parser/encoder regression for mixed vector/GPR operand classes under `+mve` vs `+mve.fp`, and the main risks are family-specific legality (for example signed-only `vqdmlah*` forms), even-register requirements, and the small allowed immediate set `{1,2,4,8}` for duplication increments.
