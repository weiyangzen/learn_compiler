# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcibi-long-conditional-jump.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcibi-long-conditional-jump.s`
Assembler expansion test for long conditional branches under `+xqcibi`, with and without `+relax`. It shows out-of-range conditional branches are rewritten as inverted short `qc.*` branches plus `jal zero`, and includes a second block proving compression happens before long-branch relaxation for `qc.e.*` forms. Dependencies are `llvm-mc`, `llvm-objdump`, `FileCheck`; integration role is branch-lowering policy coverage. Risk: `.fill`-driven absolute offsets make the test brittle to encoding-size changes; study note: each pair documents the exact inversion mapping (`beqi`↔`bnei`, `blti`↔`bgei`, unsigned equivalents).
