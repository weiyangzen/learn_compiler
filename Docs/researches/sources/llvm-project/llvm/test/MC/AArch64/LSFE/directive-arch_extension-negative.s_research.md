# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-arch_extension-negative.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-arch_extension-negative.s`
Negative test for `.arch_extension nolsfe`, confirming that explicit extension removal disables a previously enabled LSFE instruction. This is a parser state regression more than an opcode test. Risk is the same as other directive tests: stale feature bits surviving a disable directive.
