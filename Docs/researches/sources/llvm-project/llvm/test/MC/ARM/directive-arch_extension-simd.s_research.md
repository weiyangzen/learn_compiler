# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-simd.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-simd.s`
Purpose: validates `.arch_extension simd`/`nosimd` for FPARMv8-style SIMD/FP instructions on ARMv8 bases. Important symbols overlap with the FP test (`vmaxnm`, `vcvt*`, `vrint*`), showing that disabling SIMD still blocks them; integration is extension-feature interactions; risk is similarity with `fp.s`, so studying both clarifies feature partitioning.
