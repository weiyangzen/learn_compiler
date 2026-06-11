# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcili-relocations.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcili-relocations.s`
Comprehensive relocation test for `xqcili` immediates. It distinguishes absolute symbols from undefined/same-section/other-section symbols, shows that non-absolute `qc.li`/`qc.e.li` always use Qualcomm vendor relocations, and verifies how `.option relax` adds `R_RISCV_RELAX`, including for `*ABS*` in the `%qc.abs20` case. Integration role is symbol-resolution and relocation-emission coverage. Risk: absolute-symbol handling is subtle and easy to break in assembler folding. Study note: `.set abs_symbol, 0x0` is used to separate truly absolute cases from section-relative symbols.
