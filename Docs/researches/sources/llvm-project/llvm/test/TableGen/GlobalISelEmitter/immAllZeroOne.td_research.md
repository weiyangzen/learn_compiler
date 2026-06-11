# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/immAllZeroOne.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/immAllZeroOne.td`
Purpose: checks specialized matchers for vector immediates that are all zeros or all ones, plus the optimizer’s ability to group their shared headers. Integration role is guarding `GIM_CheckIsBuildVectorAllZeros/AllOnes` emission after `G_BUILD_VECTOR`/`G_BUILD_VECTOR_TRUNC` recognition; risk is missing vector type guards or collapsing the two cases.
