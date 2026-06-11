# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-sha.s

Source group: `group-007168-a3d950ab70ed`
Grouped report: `Docs/researches/groups/group-007168-a3d950ab70ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-sha.s`
Purpose: validate Znver3 scheduling for Intel SHA extensions: `sha1msg1`, `sha1msg2`, `sha1nexte`, `sha1rnds4`, `sha256msg1`, `sha256msg2`, and `sha256rnds2`, each with register and memory sources where applicable. Important results are heterogeneous costs: simple message ops are `1-2` uOps with `0.50-0.75` throughput, while `sha256msg2` is the heaviest (`4-5` uOps) and round ops/loads raise latency substantially; all primarily consume FP resources, with memory forms adding FP45 plus AGU/LSU/load pressure. Integration role is crypto-specific execution modeling for the Znver3 scheduler. Risk/study note: this file is useful for spotting instruction-class mix-ups because nearby opcodes have materially different costs despite similar syntax.
