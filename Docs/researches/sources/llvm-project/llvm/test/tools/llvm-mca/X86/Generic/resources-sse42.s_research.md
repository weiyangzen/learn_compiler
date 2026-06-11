# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-sse42.s

Source group: `group-007111-aac5b65384cd`
Grouped report: `Docs/researches/groups/group-007111-aac5b65384cd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-sse42.s`
- Purpose: validates SSE4.2 instruction-table entries.
- Important coverage: CRC32 integer instructions in 32-bit and 64-bit destinations, string/text compare families (`pcmpestri/m`, `pcmpistri/m`), and `pcmpgtq`.
- Visible configuration details: CRC32 ops are simple 1-uop register operations with memory forms adding one load uop; string-compare instructions are notably expensive, with high throughput costs (`2.33` to `3.00`) and multiple resource slots consumed. `pcmpestr*` and `pcmpistr*` also differ in uop count and latency.
- Dependencies/integration: standard `llvm-mca` + `FileCheck` golden test for generic X86 modeling.
- Risks/study notes: this file is compact but targets unusual instructions whose backend models are easy to neglect. The text-compare ops are good markers for nontrivial microcode-like modeling compared with ordinary SIMD compares.
