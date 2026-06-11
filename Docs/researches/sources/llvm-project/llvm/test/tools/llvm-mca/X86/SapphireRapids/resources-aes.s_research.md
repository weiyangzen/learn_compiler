# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-aes.s

Source group: `group-007134-a44081bea728`
Grouped report: `Docs/researches/groups/group-007134-a44081bea728_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-aes.s`
- Purpose: focused Sapphire Rapids resource-model test for AES-NI instructions and `aeskeygenassist`.
- Important configuration: `llvm-mca -instruction-tables` on `-mcpu=sapphirerapids`; the check block validates instruction info plus aggregate/per-instruction port pressure.
- Important symbols/data: `aesdec/aesenc/aesdeclast/aesenclast` are modeled as `1` uOp register forms and `2` uOp memory forms with 5/12-cycle latency; `aesimc` is heavier (`2`/`3` uOps, 8/15 cycles); `aeskeygenassist` is the standout outlier at `14` uOps and `4.00` throughput, dominating `SPRPort00/01/05`.
- Dependencies/integration: depends on AES instruction decoding, Sapphire Rapids execution-resource modeling, and `FileCheck`.
- Risks: `aeskeygenassist` is disproportionately expensive in the model, so any scheduler refinement there will noticeably change total pressure numbers. Because the suite mixes arithmetic-like AES rounds with keygen/state-transform instructions, a broad model update could break only part of the file.
- Study notes: this file is a concise reference for the difference between AES round instructions and the much costlier key-generation assist path, and for how memory operands consistently inject the expected extra load-side pressure.
