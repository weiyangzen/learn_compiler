# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVGatherScatterLowering.cpp

Source group: `group-006563-b5ebb9534e34`
Grouped report: `Docs/researches/groups/group-006563-b5ebb9534e34_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVGatherScatterLowering.cpp`
- Purpose: late IR `FunctionPass` that rewrites `llvm.masked_gather/scatter` and `llvm.vp_gather/scatter` into `experimental_vp_strided_load/store` when the pointer pattern is provably strided and legal for the RISC-V backend.
- Important symbols/config:
  - Pass state caches `RISCVSubtarget`, `RISCVTargetLowering`, `LoopInfo`, `DataLayout`, `MaybeDeadPHIs`, and a `StridedAddrs` memo table keyed by `GetElementPtrInst *`.
  - `matchStridedConstant` and `matchStridedStart` recognize vector constants, `stepvector`, and simple splat-combined arithmetic (`Add`, disjoint `Or`, `Shl`, `Mul`) as strided index generators.
  - `matchStridedRecurrence` recursively recognizes loop-carried vector IV construction, synthesizes scalar `PHI`/increment recurrence, and hoists arithmetic out of the loop where possible.
  - `determineBaseAndStride` extracts a scalar base pointer plus scalar stride from splats or vector GEPs, rejecting scalable GEP strides and many mixed-width cases.
  - `tryCreateStridedLoadStore` checks backend legality with `isLegalStridedLoadStore` and `isTypeLegal`, creates VP strided intrinsics, merges `masked_gather` passthrough with `select`, and deletes dead pointer-building code.
- Dependencies visible here:
  - Relies on LLVM IR analyses/helpers: `LoopInfo`, `ValueTracking`, `VectorUtils`, `PatternMatch`, `InstSimplifyFolder`, dead-instruction cleanup utilities.
  - Uses `TargetPassConfig` to access `RISCVTargetMachine` and current subtarget.
  - Backend legality comes from `RISCVTargetLowering`.
- Integration role:
  - This is a target-specific IR canonicalization pass before instruction selection. It converts high-level gather/scatter into forms the RVV backend can lower efficiently when fixed-length vectors are implemented via RVV strided memory ops.
  - Enabled only when the subtarget has V instructions and `useRVVForFixedLengthVectors()`.
- Risks / tricky areas:
  - Several conservatively rejected cases are explicit: masks are ignored during stride detection, scalable GEP strides are unsupported, and non-pointer-width vector indices are mostly rejected unless constant.
  - The pass creates new scalar PHIs/increments and later tries to delete old PHIs; loop-IR correctness depends on insertion-point discipline.
  - Comments note ABI-alignment fallback for VP gather/scatter is incorrect, so alignment-sensitive legality may be imperfect.
- Study notes:
  - The core mental model is “turn vector-of-pointers into scalar-base + scalar-stride.”
  - Follow `runOnFunction` -> `tryCreateStridedLoadStore` -> `determineBaseAndStride`; the recursive recurrence matcher is the hardest piece and is isolated well enough to study separately.
