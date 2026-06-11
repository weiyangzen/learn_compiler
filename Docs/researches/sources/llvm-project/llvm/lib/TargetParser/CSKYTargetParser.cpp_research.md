# Research: sources/llvm-project/llvm/lib/TargetParser/CSKYTargetParser.cpp

Source group: `group-006639-bd99137d588a`
Grouped report: `Docs/researches/groups/group-006639-bd99137d588a_research.md`

## `sources/llvm-project/llvm/lib/TargetParser/CSKYTargetParser.cpp`
- Implements CSKY arch/CPU/FPU/extension parsing and feature synthesis, with FPU modes expanded into `+fpuv2_*`, `+fpuv3_*`, and `+fdivdu` feature strings.
- It depends on `.def`-backed name tables and is structurally similar to ARM-style parsers; study note: extension handling is simpler than ARM/AArch64 because there is no visible dependency closure or neg-feature emission beyond straightforward name matching.
