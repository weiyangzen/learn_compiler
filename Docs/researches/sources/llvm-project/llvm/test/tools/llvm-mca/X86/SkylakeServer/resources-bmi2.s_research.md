# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-bmi2.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-bmi2.s`
- Purpose: validates BMI2 scheduling/resource data for `bzhi`, `mulx`, `pdep`, `pext`, `rorx`, `sarx`, `shlx`, and `shrx`.
- Important symbols/config: same `llvm-mca`/`FileCheck` harness; `CHECK` lines distinguish 32-bit and 64-bit forms and register-vs-memory operands.
- Dependencies/integration: tied to Skylake Server’s scheduler tables; especially useful for non-flag-setting BMI2 variants and multi-uOp integer multiply (`mulx`).
- Risks/study notes: `mulx` is the standout complex case, with more uOps and mixed port pressure; `pdep`/`pext` are modeled as 1-uOp but high-latency. This file is brittle to any change in load folding or multiply scheduling.
