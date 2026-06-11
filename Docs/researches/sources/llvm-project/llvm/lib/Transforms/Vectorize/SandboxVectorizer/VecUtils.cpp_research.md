# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/VecUtils.cpp

Source group: `group-006699-2d1d9ebd02ee`
Grouped report: `Docs/researches/groups/group-006699-2d1d9ebd02ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/VecUtils.cpp`
- Purpose: small utility implementations used across SandboxVectorizer.
- Important symbols: `VecUtils::getFloorPowerOf2` computes the highest power-of-two not exceeding `Num`; debug-only `dump` overloads print value/instruction bundles with indices.
- Dependencies/configuration: none beyond LLVM support/debug facilities.
- Integration role: shared helper for seed sizing and debug tracing.
- Risks/study notes: `getFloorPowerOf2(0)` returns `0`; most higher-level vector utilities are declared elsewhere, not here.
