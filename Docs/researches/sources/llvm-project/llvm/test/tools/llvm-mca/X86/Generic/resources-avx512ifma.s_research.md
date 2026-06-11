# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512ifma.s

Source group: `group-007109-d7ceb5707390`
Grouped report: `Docs/researches/groups/group-007109-d7ceb5707390_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512ifma.s`
Purpose: verifies generic MCA modeling for full-width AVX-512 IFMA instructions `vpmadd52huq` and `vpmadd52luq`. Important symbols/configuration are the `RUN` line, ZMM register/memory/broadcast `{1to8}` forms, and mask/zero-mask variants, with expected instruction metrics and `SBPort*` resource tables emitted by `llvm-mca -instruction-tables`. Integration role: this is a scheduler-model regression guard for integer fused multiply-add-52 instructions in the Generic X86 backend. Risks: all expectations are exact numeric checks, so even benign tuning to scheduling data will require regeneration; coverage is limited to ZMM forms in this file, with VL forms split elsewhere. Study notes: both opcodes are modeled identically here, as single-uOp/5-cycle register ops, memory variants adding one load uOp and port-23 pressure but not changing reciprocal throughput.
