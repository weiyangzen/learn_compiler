# Research: sources/mold/test/arch-x86_64-relax.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-relax.sh`
Large x86-64 relaxation regression. Many `foo@gotpcrel(%rip)` loads into different registers should relax to `lea` for a local symbol, and indirect `call`/`jmp` through GOTPCREL should relax to direct transfers. This covers register-encoding breadth and deterministic disassembly.
