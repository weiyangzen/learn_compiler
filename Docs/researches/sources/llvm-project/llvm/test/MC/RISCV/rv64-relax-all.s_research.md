# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64-relax-all.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64-relax-all.s`
Relaxation behavior test comparing normal assembly vs `--mc-relax-all` for compressed branches and jumps. It shows `c.beqz` may relax into inverted-branch plus `jal`, and `c.j` into `jal`; risk is dependence on exact relaxation strategy, not just final reachability.
