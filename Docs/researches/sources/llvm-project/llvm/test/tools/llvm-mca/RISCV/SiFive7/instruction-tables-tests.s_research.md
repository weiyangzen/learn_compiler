# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/instruction-tables-tests.s

Source group: `group-007075-d52d72dc088d`
Grouped report: `Docs/researches/groups/group-007075-d52d72dc088d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/instruction-tables-tests.s`
- Purpose: exhaustive format regression for llvm-mca `-instruction-tables` output modes on `sifive-u74` with vectors enabled.
- Important configuration: many `RUN:` lines sweep `-instruction-tables` values `normal`, `none`, and `full`, optionally combined with `-show-barriers` and `-show-encoding`. The body is only `vsetvli ... // Comment` and `vlm.v`, while checks validate column layouts, resource listings, opcode names (`VSETVLI`, `VLM_V`), bypass/resource annotations, encoding bytes, and the presence or absence of barrier columns.
- Dependencies: llvm-mca formatting logic, RISCV vector scheduling data, FileCheck prefix selection.
- Integration role: this is a presentation-contract test, ensuring CLI flags alter output structure exactly as intended while leaving core performance numbers stable.
- Risks: highly brittle to output formatting changes; even column or label renames will force widespread check churn. It also mixes semantic checks with formatting checks, so failures may be noisy.
- Study notes: this file is the clearest visible reference for how llvm-mca’s “normal” versus “full” instruction table modes differ, especially around resources, LLVM opcode names, and encoding display.
