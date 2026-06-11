# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchTargetTransformInfo.cpp

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchTargetTransformInfo.cpp`
Purpose: provides LoongArch-specific TTI answers for register widths/counts, popcount support, prefetching, reduction handling, and `memcmp` expansion.
Important symbols/configuration: vector register width is 256 with LASX, 128 with LSX, else default; register counts are hard-coded (`GPRRC` = 30 allocatable scalar regs, `FPRRC`/`VRRC` contingent on features); `getPopcntSupport` is fast only with LSX; `enableMemCmpExpansion` is gated by `hasUAL()`.
Dependencies: `LoongArchSubtarget`, `LoongArchTargetLowering`, LLVM `TTI`.
Integration role: feeds mid-end and late scalar/vector heuristics with target-aware capabilities and preferences.
Risks: register-count and width answers are heuristic-facing and can materially affect vectorization/unrolling/interleaving. `shouldExpandReduction` suppresses expansion only for a specific intrinsic subset.
Study notes: this is where LSX/LASX begin to influence optimizer cost models, not just instruction selection.
