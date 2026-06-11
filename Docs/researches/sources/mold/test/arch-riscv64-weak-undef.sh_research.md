# Research: sources/mold/test/arch-riscv64-weak-undef.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-riscv64-weak-undef.sh`
Static-link regression for weak undefined symbols on RISC-V. Taking the address of weak `bar` and printing it must yield `0`, covering unresolved-weak claiming behavior.
