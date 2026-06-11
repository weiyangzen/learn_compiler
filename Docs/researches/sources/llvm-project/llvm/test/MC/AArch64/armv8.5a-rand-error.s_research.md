# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-rand-error.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-rand-error.s`
Negative parser test for random-number sysregs. It rejects `mrs rndr`/`mrs rndrrs` without a destination and also rejects reversed operand order like `mrs rndr, x0`. This guards sysreg syntax, not feature gating.
