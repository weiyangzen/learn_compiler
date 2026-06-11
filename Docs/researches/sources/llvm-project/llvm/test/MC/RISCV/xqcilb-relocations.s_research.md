# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcilb-relocations.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcilb-relocations.s`
Relocation-policy test for `xqcilb` jumps. Under `.option exact`, unresolved or non-absolute targets use `R_RISCV_VENDOR` + `R_RISCV_QC_E_CALL_PLT`, while same-section exact targets may resolve directly; under `.option relax`/`.option noexact`, the same custom relocation pair remains but now adds `R_RISCV_RELAX`, and alias printing may become generic `j`/`jal`. Integration role is linker-facing ABI coverage for custom long jumps. Risk: symbol-resolution behavior depends on exact/relax settings and assembler compression heuristics. Study note: unlike standard `JAL`, both `qc.e.j` and `qc.e.jal` share the Qualcomm call-PLT relocation family.
