# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-fma.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-fma.s`
- Purpose: exhaustive Broadwell FMA/FMSUB/FNMADD/FNMSUB coverage across operand orderings (`132/213/231`), data types (`pd/ps/sd/ss`), widths, and memory-source variants.
- Important symbols/configuration: all register forms are modeled as 1 uOp, latency 5, throughput 0.50; memory forms become 2 uOps with added load latency; resource pressure is concentrated on `BWPort0` and `BWPort1`, with memory forms also using ports 2/3.
- Dependencies/integration: validates the Broadwell FMA execution model and canonical instruction spelling produced by `llvm-mca`; heavily exercises generated FileCheck tables.
- Risks: because many mnemonics are expected to share identical metrics, any backend split by width/type/ordering will cause broad golden diffs; file size also makes failures noisy.
- Study notes: this file is effectively a matrix test proving that Broadwell treats a large family of FMA-class instructions uniformly except for memory-source penalties and YMM load-latency bumps.
