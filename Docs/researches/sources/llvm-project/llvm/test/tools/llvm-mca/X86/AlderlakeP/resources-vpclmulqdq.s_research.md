# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-vpclmulqdq.s

Source group: `group-007084-2bd3853b7e99`
Grouped report: `Docs/researches/groups/group-007084-2bd3853b7e99_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-vpclmulqdq.s`
Purpose: minimal Alder Lake regression test for AVX-encoded carry-less multiply (`vpclmulqdq`) in YMM form.

Important symbols/configuration: only two test instructions are present, register-source and memory-source `vpclmulqdq $11, ...`, under the same `llvm-mca -mcpu=alderlake -instruction-tables` harness. The immediate `$11` fixes one lane-selection mode.

Dependencies/integration role: this file provides a focused check that the Alder Lake model exposes the expected CLMUL cost and port usage for the AVX form, and that the memory form adds the standard load-side pressure. It complements broader crypto tests like `resources-vaes.s`.

Risks: because only one immediate and one width are tested, the file does not validate alternate immediates or other vector widths. It also has little redundancy, so printer-format changes around operand order or immediate formatting would break the whole test.

Study notes: the checked model is simple and stable-looking: register form is `1` uop, latency `3`, throughput `1.00`, all compute pressure on port 5; memory form adds port 2/3/10 load pressure and raises latency to `11`.
