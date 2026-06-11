# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/reg-move-elimination-x87.s

Source group: `group-007165-ae88be2d940b`
Grouped report: `Docs/researches/groups/group-007165-ae88be2d940b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/reg-move-elimination-x87.s`
- Purpose: proves `fxch` on the x87 stack is modeled as an executed, serialized instruction rather than a free rename.
- Important configuration: one `LLVM-MCA` region with `fxch %st(0)` through `fxch %st(7)` plus a final `fxch %st(0)`; `RUN` uses `-iterations=1000 -timeline -register-file-stats`.
- Key expectations: each `fxch` is `1` uOp, latency `1`, throughput `1.00`, and marked with side effects (`U`); total mappings created is `9000`, max live `100`, and resource pressure lands on all four integer ALUs rather than FP execution units.
- Integration role: locks down special x87-stack modeling, including non-elimination, queue buildup, and side-effect classification in llvm-mca output.
- Risks/study notes: the summary shows total mappings but zero mappings in the named FP/Integer PRFs, so x87 clearly uses separate internal accounting; that makes this test especially sensitive to how llvm-mca reports legacy register files.
