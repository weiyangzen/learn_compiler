# Research: sources/mold/test/arch-riscv64-relax-j.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-riscv64-relax-j.sh`
Checks that call sequences can relax to plain `j` on RISC-V, with and without compressed ISA input. Runtime just verifies executability; disassembly asserts the relaxed control transfer form.
