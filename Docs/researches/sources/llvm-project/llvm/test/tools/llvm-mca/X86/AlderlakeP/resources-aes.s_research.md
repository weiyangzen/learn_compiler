# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-aes.s

Source group: `group-007081-7bc3f879c44e`
Grouped report: `Docs/researches/groups/group-007081-7bc3f879c44e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-aes.s`
- Purpose: instruction-table/resource test for AES-family x86 ops on Alder Lake: `aesdec`, `aesdeclast`, `aesenc`, `aesenclast`, `aesimc`, `aeskeygenassist`.
- Important symbols/config: both register and memory-source forms are covered; checks include detailed port pressure.
- Dependencies: `llvm-mca`, Alder Lake x86 scheduling tables, AES instruction modeling.
- Integration role: validates crypto instruction cost and port usage, especially the much heavier `aeskeygenassist`.
- Risks: the `aeskeygenassist` expectations are extremely specific (`14` uOps, throughput `4.00`), so any model refinement will ripple through this file.
- Study notes: `aesdec/aesenc/...` are light (`1` uOp register, `2` uOps memory, latency `5/12`), `aesimc` is slightly heavier (`2/3` uOps), and `aeskeygenassist` is the outlier with very high uOp count and mixed pressure on ports `00/01/05/06`.
