# Research: sources/llvm-project/llvm/test/MC/RISCV/rvf-user-csr-names.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvf-user-csr-names.s`
CSR-name mapping test for user FP CSRs `fflags`, `frm`, and `fcsr`, checked both by symbolic name and raw uimm12. It also verifies that objdump with `+f` prefers aliases like `frflags/frrm/frcsr`, while without `F` it falls back to plain CSR syntax.
