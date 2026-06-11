# Research: sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/KnownFPClassTest.cpp

Source group: `group-007233-eef51c251255`
Grouped report: `Docs/researches/groups/group-007233-eef51c251255_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/KnownFPClassTest.cpp`
- Purpose: regression/spec test suite for `GISelValueTracking::computeKnownFPClass`, using MIR snippets to check inferred `KnownFPClass` bitmasks and `SignBit` on AArch64 GlobalISel virtual registers.
- Important symbols: `AArch64GISelMITest`, `GISelValueTracking`, `KnownFPClass`, FP-class flags such as `fcPosZero`, `fcNegZero`, `fcInf`, `fcNan`, `fcAllFlags`; almost every test extracts the source of a terminal `COPY` and queries it.
- Coverage visible here: constants, `G_IMPLICIT_DEF`, vectors, `G_FPEXT`/`G_FPTRUNC`, `G_SELECT`, `G_FNEG`/`G_FABS`/`G_FCOPYSIGN`, int-to-fp casts, arithmetic (`G_FADD`, `G_FMUL`, `G_FDIV`, `G_FREM`, `G_FMA`), transcendental/log ops (`G_FLOG`, `G_FSINH`, `G_FCOSH`, `G_FTANH`, `G_FASIN`, `G_FACOS`, `G_FATAN`, `G_FATAN2`), vector assembly/shuffle/extract/insert, and `G_FPOWI`.
- Dependencies/integration: depends on MIR parsing in `GISelMITest`, target setup via `TM`, and the value-tracking implementation in `llvm/CodeGen/GlobalISel/GISelValueTracking.h`; this file is effectively the behavior contract for FP-class propagation used by later legalization/combining logic.
- Risks: highly exact oracle tests are brittle against intentional widening/narrowing of conservatism in `computeKnownFPClass`; many cases rely on fast-math flags (`nnan`, `ninf`) being interpreted precisely; some MIR constants use non-obvious hex forms for infinities; there is at least one explicit TODO for missing `powi(0/nan, exp>0)` coverage.
- Study notes: read by opcode family, not test-by-test. The key pattern is “known class intersection/union through dataflow,” with vectors treated lane-wise only when every visible lane supports the same conclusion.
