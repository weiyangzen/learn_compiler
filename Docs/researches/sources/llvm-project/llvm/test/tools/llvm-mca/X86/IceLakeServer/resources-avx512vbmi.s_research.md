# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vbmi.s

Source group: `group-007120-8177d22bb409`
Grouped report: `Docs/researches/groups/group-007120-8177d22bb409_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vbmi.s`
Purpose: `llvm-mca` resource-model test for AVX-512VBMI ZMM instructions on Ice Lake Server.
Important symbols/configuration: Exercises `vpermb`, `vpermi2b`, `vpermt2b`, and `vpmultishiftqb`, with masked/zero-masked variants and memory forms; `vpmultishiftqb` also includes `{1to8}` broadcast-memory. Permute-family ops are modeled at `1`/`2` uOps, `3`/`10` cycle latency, `1.00` throughput; `vpmultishiftqb` is `1`/`2` uOps, `1`/`8` cycle latency, `1.00` throughput.
Dependencies/integration: Validates VBMI parsing plus Ice Lake execution-port assignments through `llvm-mca`.
Risks: Coverage is ZMM-only, so width-specific behavior is left to other files. Because all three permute mnemonics share the same expected costs, backend changes to only one instruction class might be easy to overlook in review.
Study notes: The resource tables clearly separate the families: `vper*` consume port 5, while `vpmultishiftqb` consumes port 0; memory variants add the usual balanced load pressure.
