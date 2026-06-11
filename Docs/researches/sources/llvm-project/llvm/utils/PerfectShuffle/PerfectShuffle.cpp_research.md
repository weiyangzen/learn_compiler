# Research: sources/llvm-project/llvm/utils/PerfectShuffle/PerfectShuffle.cpp

Source group: `group-007273-61e102f40701`
Grouped report: `Docs/researches/groups/group-007273-61e102f40701_research.md`

## `sources/llvm-project/llvm/utils/PerfectShuffle/PerfectShuffle.cpp`
- Purpose: brute-force/dynamic-programming generator for optimal 4-lane vector shuffle sequences over two input vectors, emitting a compact lookup table. In this visible build it is configured for NEON (`GENERATE_NEON`, `GENERATE_NEON_INS`).
- Important symbols/configuration: mask encoding helpers (`MakeMask`, `getMaskElt`, `setMaskElt`, `isValidMask`, `hasUndefElements`, `getCompressedMask`); global DP table `ShufTab[65536]`; operator registry `TheOperators`; `Operator` abstraction with shuffle mask/opcode/cost; special `InsOp` for NEON lane insertion repair.
- Core algorithm: seed zero-cost base masks `0x0123` and `0x4567`, iteratively relax costs until no change. The loop first canonicalizes undef-containing masks to the cheapest compatible concrete mask, then applies NEON-specific insert optimizations, then evaluates every operator over reachable `LHS`/`RHS` masks. `EvaluateOps` recomputes effective cost with shared subexpressions to avoid overcounting.
- Output/integration role: prints comments with cost histogram and a `PerfectShuffleTable[6561+1]` where each 32-bit entry encodes saturated cost, opcode, and compressed LHS/RHS producer masks. This is generator-side tooling for backend shuffle-lowering tables, not runtime matching code.
- Risks/study notes: algorithm is intentionally exhaustive and expensive; comments cite ~30s historically for release/AltiVec. Many behaviors are compile-time gated by macros, so the emitted table and even operator set depend entirely on preprocessor configuration. The special handling of `undef` lanes and NEON insert/D-register moves is key to understanding why some apparently concrete masks inherit cheaper plans.
