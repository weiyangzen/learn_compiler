# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vaes.s

Source group: `group-007120-8177d22bb409`
Grouped report: `Docs/researches/groups/group-007120-8177d22bb409_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vaes.s`
Purpose: Ice Lake `llvm-mca` regression for ZMM VAES instructions.
Important symbols/configuration: Covers `vaesdec`, `vaesdeclast`, `vaesenc`, and `vaesenclast`, each in register and memory-source forms. All are modeled uniformly: `1` uOp, `4` cycle latency, `1.00` throughput for register forms; `2` uOps, `10` cycle latency for memory forms.
Dependencies/integration: Depends on LLVM’s VAES instruction definitions and Ice Lake scheduler tables; this is a compact sanity check that the four AES round variants behave identically in the throughput model.
Risks: Narrow coverage: no masking and no wider variant diversity beyond ZMM. If future modeling differentiates encrypt/decrypt or last-round behavior, this file will need coordinated updates.
Study notes: Resource pressure is minimal and clear: execution on port 0, with memory forms adding balanced port-2/3 load cost only.
