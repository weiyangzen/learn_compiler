# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vbmi2vl.s

Source group: `group-007109-d7ceb5707390`
Grouped report: `Docs/researches/groups/group-007109-d7ceb5707390_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vbmi2vl.s`
Purpose: VL companion to the VBMI2 ZMM test, extending the same opcode families to XMM and YMM encodings. Important coverage includes width-specific broadcast forms (`{1to4}`/`{1to8}` for dword, `{1to2}`/`{1to4}` for qword), plus the same masked and zero-masked patterns for compress, expand, and shift-double instructions. Integration role: this file ensures Generic X86 scheduling entries for AVX-512VL versions stay aligned with the full-width definitions while still preserving width-specific load latencies. Risks: the file is extremely repetitive and therefore vulnerable to generation or editing mistakes; any one-off width discrepancy could be hard to spot manually. Study notes: XMM memory shift forms typically model 11-cycle latency and YMM memory shift forms 12, while reg-reg forms remain uniform; compress/expand keep the same side-effect/load-store expectations as the ZMM file, but their overall resource totals double because both XMM and YMM matrices are present.
