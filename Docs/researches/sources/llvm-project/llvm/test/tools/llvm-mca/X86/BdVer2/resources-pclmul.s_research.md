# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-pclmul.s

Source group: `group-007092-6d74f284e79b`
Grouped report: `Docs/researches/groups/group-007092-6d74f284e79b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-pclmul.s`
- Purpose: regression test for carry-less multiply (`pclmulqdq`) on BdVer2.
- Important symbols/configuration: two forms only, register and memory-source. Register form is 5 uOps, latency 12, throughput 7.00; memory form is 6 uOps, latency 17, same throughput.
- Dependencies/integration role: validates crypto-relevant SIMD integer multiply modeling, likely used by codegen and performance analysis for GHASH-like kernels.
- Risks: high latency and specialized resource usage make this instruction sensitive to vector-multiply itinerary changes. The immediate operand `$11` is part of the canonical printed form and matters for check stability.
- Study notes: pressure lands heavily on `PdFPMMA` with a small `PdFPU0` component; memory form adds AGU/load pressure but not additional execution-port diversity.
