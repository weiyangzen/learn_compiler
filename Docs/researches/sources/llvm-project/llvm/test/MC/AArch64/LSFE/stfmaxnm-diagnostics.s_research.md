# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmaxnm-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmaxnm-diagnostics.s`
Negative tests for `stfmaxnm`/`stbfmaxnm` and their `*nml` variants, checking the same width and addressing constraints as the rest of LSFE. This makes sure the “number” variants are not accepted with broader operand shapes. Study note: the store `nm` family only has plain and `l` forms in this subset.
