# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/addsvl.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addsvl.s`
Positive encoding coverage for `addsvl`, again with low/high immediate bounds and `sp` handling. This is structurally parallel to `addspl.s`, making it useful for comparing SPL-vs-SVL opcode fields. Integration role is scalar SME helper instruction coverage.
