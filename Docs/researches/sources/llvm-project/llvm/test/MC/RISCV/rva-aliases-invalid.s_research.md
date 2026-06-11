# Research: sources/llvm-project/llvm/test/MC/RISCV/rva-aliases-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rva-aliases-invalid.s`
Large invalid suite for atomic alias/custom-parser handling of `lr.w`, `sc.w`, and `amo*.w` using `0(reg)` syntax. It focuses on diagnostics for missing parentheses, nonzero offsets, non-registers, FP-register misuse, and missing `)`; this is strongly parser-integration oriented rather than encoding oriented.
