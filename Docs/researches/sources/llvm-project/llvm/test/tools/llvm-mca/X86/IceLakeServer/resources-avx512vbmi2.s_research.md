# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vbmi2.s

Source group: `group-007120-8177d22bb409`
Grouped report: `Docs/researches/groups/group-007120-8177d22bb409_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vbmi2.s`
Purpose: Broad Ice Lake scheduler test for AVX-512VBMI2 instructions, especially compress/expand and cross-lane shift families.
Important symbols/configuration: Covers `vpcompress{b,w}`, `vpexpand{b,w}`, and many `vpshl*`/`vpshr*` immediate and variable-count forms, including mask/zero-mask and broadcast-memory variants where applicable. `CHECK` asserts not just uOps/latency/throughput but also `HasSideEffects (U)` flags for some register `vpcompress*`/`vpexpand*` forms. Shift families are modeled uniformly around `1`/`2` uOps, `5`/`12` cycle latency, `0.50` throughput; compress/expand forms are `1`/`2` uOps, `3`/`10` cycle latency, `1.00` throughput.
Dependencies/integration: Strongly tied to LLVM’s memory-side-effect modeling and Ice Lake resource tables; this is one of the denser ABI/tooling-relevant scheduler tests in the subset.
Risks: The visible `U` side-effect expectations are easy to regress because they depend on more than pure scheduling. The file is large and repetitive, so accidental omission or regeneration noise is a maintenance hazard. Broadcast spellings (`{1to16}`, `{1to8}`) must stay aligned with element widths.
Study notes: Compress/expand register forms map to port 5, unlike the shift families which split across ports 0 and 5. Memory forms consistently add port-2/3 pressure, making this file useful for studying how LLVM models both execution and memory behavior together.
