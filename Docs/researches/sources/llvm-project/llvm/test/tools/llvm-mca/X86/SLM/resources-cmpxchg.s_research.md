# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-cmpxchg.s

Source group: `group-007130-ebd0ba8761c6`
Grouped report: `Docs/researches/groups/group-007130-ebd0ba8761c6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-cmpxchg.s`
- Purpose: regression for `cmpxchg8b`/`cmpxchg16b`, with and without `lock`, on Silvermont.
- Important configuration: four instructions only, all memory forms; `RUN` uses `-instruction-tables`.
- Important symbols/data: all variants are modeled identically at `8` uOps, latency `10`, throughput `3.00`, `MayLoad` and `MayStore`; resource usage is `SLM_IEC_RSV0/1` plus `SLM_MEC_RSV`.
- Dependencies: `llvm-mca` memory-RMW modeling and lock-prefix handling.
- Integration role: checks that locked and unlocked forms share the same current MCA cost model here; if the backend later distinguishes them, this file will surface that immediately.
- Risks/study notes: the identical checks for locked and unlocked forms suggest MCA is abstracting away coherence/serialization effects beyond basic side-effect flags. That is a modeling choice worth remembering when interpreting performance numbers.
