# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-rdseed.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-rdseed.s`
Purpose: same structure as `rdrand.s`, but for `rdseed`. Important result is identical metadata across widths: `1 uOp / 100 cyc / 0.33 RT`, side-effecting, balanced SBPort0/1/5 pressure. Integration role: ensures `rdseed` remains modeled as a heavyweight special instruction distinct from normal integer ops. Study note: useful mostly as a parity check against `rdrand`.
