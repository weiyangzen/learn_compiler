# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmax-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmax-diagnostics.s`
Negative operand checks for `stfmax`/`stbfmax` and `stfmaxl`/`stbfmaxl`, mostly identical in shape to the add/min diagnostics but for the max store family. This is primarily about rejecting wrong widths and illegal addressing. Integration role is semantic validation parity across LSFE store families.
