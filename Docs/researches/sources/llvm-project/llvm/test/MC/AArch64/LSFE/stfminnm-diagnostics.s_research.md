# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfminnm-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfminnm-diagnostics.s`
Negative tests for `stfminnm`/`stbfminnm` and `*nml`, matching the pattern of the other store diagnostics. It ensures the minimum-number forms do not silently accept broader address syntax or wrong widths. Integration role is consistency checking across all LSFE store-number variants.
