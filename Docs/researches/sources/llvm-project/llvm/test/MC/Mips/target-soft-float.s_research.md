# Research: sources/llvm-project/llvm/test/MC/Mips/target-soft-float.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/target-soft-float.s`
Large negative feature-gating test for soft-float targets across `mips32`, `mips64`, `mips32r2`, and `mips32r6`. It enumerates classic FP arithmetic, FP loads/stores/moves, R2-only FP ops, and R6 compare/select/class instructions to ensure all are rejected when FPU features are disabled; this is broad regression coverage for target-feature plumbing.
