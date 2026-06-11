# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-aes.s

Source group: `group-007125-88cf5b6b9012`
Grouped report: `Docs/researches/groups/group-007125-88cf5b6b9012_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-aes.s`
- Purpose: instruction-table/resource-model test for Lunarlake AES instructions, covering register and memory forms of `aesdec`, `aesdeclast`, `aesenc`, and `aesenclast`.
- Important configuration: `-mcpu=lunarlake -instruction-tables`; the file checks per-instruction uOps/latency/throughput plus resource pressure tables.
- Important symbols/configuration: register forms are modeled as `1` uOp, latency `3`, throughput `2.00`. Memory forms are `2` uOps, latency `11`, throughput `2.33`, and marked `MayLoad`.
- Dependencies/integration role: depends on the Lunarlake port model and AES instruction scheduling definitions inside LLVM’s X86 backend, with `FileCheck` validating that all four AES operations share the same modeled cost shape.
- Risks: narrow coverage. It does not test wider VAES forms, stores, or interaction with masking/EVEX encodings, so it only protects this specific SSE-style AES subset.
- Study notes: resource attribution cleanly separates compute from memory. Register-only AES uses vector resources `LNLPVPort00/01`; memory forms add pressure on `LNLPPort20/21/22`, showing the model treats the load side explicitly rather than folding it into the crypto execution ports.
