# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVTargetTransformInfo.cpp

Source group: `group-006577-9136de7d76be`
Grouped report: `Docs/researches/groups/group-006577-9136de7d76be_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVTargetTransformInfo.cpp`
Purpose: main RISC-V `TargetTransformInfo` implementation for LLVM IR-level cost modeling and vectorization heuristics. It answers optimizer queries for immediates, vector shuffles, masked memory ops, reductions, casts, arithmetic, loop unrolling, addressing, memcmp expansion, outlining, and some InstCombine hooks.

Important symbols/configuration:
- Hidden CLI knobs: `riscv-v-register-bit-width-lmul`, `riscv-v-slp-max-vf`, `riscv-v-min-trip-count`, `enable-riscv-or-like-select`.
- Core helpers: `getRISCVInstructionCost`, `getEstimatedVLFor`, `getStaticDataAddrGenerationCost`, `getConstantPoolLoadCost`, `getSlideCost`.
- Immediate folding heuristics: `canUseShiftPair`, `canUseShiftCmp`, `getIntImmCostImpl`.
- Shuffle modeling paths: direct RVV op costing, `costShuffleViaSplitting`, `costShuffleViaVRegSplitting`, fixed-length special cases, scalable-vector fallback.
- Large intrinsic and reduction cost tables/handlers: `VectorIntrinsicCostTable`, `getIntrinsicInstrCost`, `getArithmeticReductionCost`, `getMinMaxReductionCost`, `getExtendedReductionCost`.
- MI/IR optimization hooks: `isProfitableToSinkOperands`, `shouldTreatInstructionLikeSelect`, `instCombineIntrinsic`.

Dependencies:
- Uses `RISCVSubtarget`/`RISCVTargetLowering` heavily for extension checks (`Zbb`, `Zbs`, `Zvbb`, `V`, `P`, `bf16/f16`, segment-load features, fusion flags, fixed-length-via-RVV policy).
- Relies on LLVM generic TTI infrastructure (`BasicTTIImplBase`, `TargetTransformInfo`) and RVV lowering helpers (`RISCVMatInt`, `processShuffleMasks`, legalization queries).
- Many cost paths are tied to `MVT` legalization and `LMUL` scaling.

Integration role:
- Feeds LoopVectorize, SLP, InstCombine, mem intrinsic lowering, unrolling, LSR, reduction expansion, and code size/throughput modeling for the RISC-V backend.
- Encodes many backend-specific legal/illegal cases so mid-end transforms avoid generating RVV patterns the backend cannot lower profitably.

Risks:
- Numerous conservative fallbacks to `BaseT` or `getInvalid`; profitability can shift sharply with legalization details.
- Repeated “P extension fixed vectors” escape hatch returns constant cost `1`, explicitly avoiding crashes but weakening model quality.
- Some comments mark approximation gaps: scalable shuffle modeling, memory-op over/undercosting, `VL` estimates, ordered reduction handling, and split-vector special cases.
- Behavior depends on subtarget feature combinations; uncommon extension mixes may be lightly modeled.

Study notes:
- Read in clusters: immediates/materialization, shuffle costs, masked/strided/interleaved memory, reductions, casts/arithmetic, then loop/unrolling hooks.
- Watch the distinction between fixed vectors lowered through RVV vs native scalable vectors.
- Many “free” costs mean “avoid hoisting/materializing” rather than “zero machine instructions.”
