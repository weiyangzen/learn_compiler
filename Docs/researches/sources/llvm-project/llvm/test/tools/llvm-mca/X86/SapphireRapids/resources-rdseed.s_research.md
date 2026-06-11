# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-rdseed.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-rdseed.s`
Same structure as `rdrand.s`, but for `rdseed`; it keeps the same 25-uOp/`7.00` throughput shape with slightly different latency and a different port-pressure mix. Purpose and integration role are identical: protect special-case hardware RNG seed instruction modeling. Study note: the close parallel with `rdrand` makes discrepancies between the two especially meaningful.
