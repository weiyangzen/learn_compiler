# Research: sources/mold/test/arch-riscv64-global-pointer.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-riscv64-global-pointer.sh`
Checks when mold exports synthetic `__global_pointer$`. Executables built with `-fno-PIE` and `-fPIE` must show it in dynamic symbols, while DSOs must not. This directly exercises architecture-specific synthetic-symbol export policy.
