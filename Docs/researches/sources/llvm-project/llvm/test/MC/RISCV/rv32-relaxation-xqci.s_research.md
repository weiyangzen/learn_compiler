# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32-relaxation-xqci.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32-relaxation-xqci.s`
Split-file relaxation test that combines standard compressed jumps with the custom Xqcilb extended jump forms. `pass.s` shows LLVM can shrink or widen among `c.j`, `c.jal`, `jal`, `qc.e.j`, and `qc.e.jal` depending on range and target kind, while `fail.s` proves `jal t1` has no legal far-extension path; this is the key study file for custom-extension-assisted relaxation.
