# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-aes.s

Source group: `group-007165-ae88be2d940b`
Grouped report: `Docs/researches/groups/group-007165-ae88be2d940b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-aes.s`
- Purpose: instruction-table coverage for AES-NI instructions on Znver3: `aesdec`, `aesdeclast`, `aesenc`, `aesenclast`, `aesimc`, and `aeskeygenassist`.
- Important configuration: `RUN` uses `-instruction-tables`; each opcode appears in register-source and memory-source form, with `aeskeygenassist` using immediate `$22`.
- Key expectations: all forms are `1` uOp; register forms have latency `4`, throughput `0.50`; memory forms have latency `11`, `MayLoad`, and add `Zn3FP45` plus evenly split LSU/load pressure, while base compute pressure sits on `Zn3FP0` and `Zn3FP1`.
- Integration role: validates the Zen 3 AES scheduling model, especially that load-folded forms remain single-uOp in llvm-mca while carrying extra memory-resource cost.
- Risks/study notes: only scalar-XMM AES forms are covered; the immediate in `aeskeygenassist` is likely semantically irrelevant for timing here, so this is primarily a microarchitectural cost regression test rather than semantic coverage.
