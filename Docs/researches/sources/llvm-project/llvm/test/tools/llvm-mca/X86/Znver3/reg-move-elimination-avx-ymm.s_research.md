# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/reg-move-elimination-avx-ymm.s

Source group: `group-007164-eac69fc42298`
Grouped report: `Docs/researches/groups/group-007164-eac69fc42298_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/reg-move-elimination-avx-ymm.s`

Purpose: companion regression test for the same Zen 3 move-elimination behavior, but on 256-bit AVX/YMM registers. It verifies that the same six AVX move mnemonics remain fully eliminable when widened from XMM to YMM.

Important symbols/configuration: configuration is the same `RUN:` pipeline as the XMM file, again using `llvm-mca` with timeline and register-file stats enabled. The six code regions mirror the XMM test exactly, but use `%ymm0`..`%ymm15`. Expected results are also identical per region: `16000` instructions/uOps, `2668` cycles, dispatch width `6`, `Block RThroughput: 2.7`, per-instruction `1` uOp with `0` latency and `0.17` throughput, no resource pressure, and `Zn3FpPRF` statistics showing `16000/16000` optimizable/eliminated moves and no mappings created.

Dependencies and integration role: depends on `llvm-mca`, `FileCheck`, and the Znver3 model’s understanding of AVX register renaming across YMM widths. In the LLVM test suite this complements the XMM case to ensure the modeled move-elimination rule is width-stable for AVX vector registers, not accidentally restricted to 128-bit forms.

Risks: same brittleness as the XMM file, amplified by near-total duplication. Since the expected numbers are unchanged from the XMM version, the test is strong for “still fully eliminated” but weak for distinguishing any width-specific secondary effects that might matter in future models. It also does not exercise ZMM/EVEX forms, memory operands, cross-domain moves, or imperfect-elimination cases.

Study notes: the notable result is that widening to YMM does not change the modeled rename behavior at all in this test: no extra pressure, no extra mappings, and no extra latency. That makes this file useful as a quick check that the Znver3 `llvm-mca` model treats AVX YMM register-register moves as rename-only operations, matching the same semantic bucket as the XMM variants.
