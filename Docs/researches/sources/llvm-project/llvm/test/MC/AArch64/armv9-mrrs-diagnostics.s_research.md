# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9-mrrs-diagnostics.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9-mrrs-diagnostics.s`
Diagnostics for `mrrs`, enforcing that destination registers form an even/odd consecutive pair and that malformed operand orderings are rejected. The comments also show hidden dependencies on `+the`, `+el2vmsa`, and `+vh` for some tested sysregs.
