# Research: sources/llvm-project/llvm/test/MC/Mips/msa/test_2rf.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_2rf.s`
- Purpose/coverage: positive encoding suite for floating-point/format-conversion style 2-register MSA instructions such as `fclass.*`, `fexupl/exupr`, `ffint_*`, `ffql/ffqr`, `flog2.*`, `frint.*`, `frcp.*`, `frsqrt.*`, `fsqrt.*`, `ftint_*`, and `ftrunc_*`.
- Notes: This file concentrates floating/vector functional units without involving 3-register dataflow. Study note: it shows the naming pattern LLVM uses for scalar-format semantics mapped into vector lanes.
