# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vpclmulqdqvl.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vpclmulqdqvl.s`
Purpose: VL version of the VPCLMULQDQ scheduler test for XMM and YMM widths. Important coverage: both widths use the same immediate `$11`, and both are asserted identical at 1 uOp/6-cycle/1.00 throughput for reg forms and 2 uOps/12-cycle for memory forms. Dependencies/integration: verifies that width does not change the Ice Lake Server throughput model for these VL encodings. Risks/study notes: because XMM and YMM are expected to collapse to the same numbers, this is a good canary for accidental width-specific table drift.
