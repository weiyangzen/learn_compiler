# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vbmi.s

Source group: `group-007109-d7ceb5707390`
Grouped report: `Docs/researches/groups/group-007109-d7ceb5707390_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vbmi.s`
Purpose: validates Generic X86 MCA modeling for AVX-512 VBMI ZMM instructions `vpermb`, `vpermi2b`, `vpermt2b`, and `vpmultishiftqb`. Important coverage includes register vs memory-source forms, masks/zero-masks, and one broadcast load case for `vpmultishiftqb` (`{1to8}`). Integration role: it protects the scheduler/resource description for byte-permute and multi-shift instructions, which have different execution-port behavior despite similar syntax. Risks: the test assumes masked variants have identical performance/resource behavior to unmasked ones; if backend modeling ever differentiates them, this file will need structural expansion. Study notes: `vpermb`/`vpermi2b`/`vpermt2b` are modeled as 1-cycle, throughput-1.00 operations entirely on `SBPort5`, while `vpmultishiftqb` is throughput-0.50 and splits work between `SBPort1` and `SBPort5`, with memory/broadcast forms adding port-23 load pressure.
