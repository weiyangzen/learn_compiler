# Research: sources/mold/test/arch-riscv64-global-pointer-dso.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-riscv64-global-pointer-dso.sh`
Verifies a DSO-exported `__global_pointer$` does not break a consumer using `la __global_pointer$`. The executable simply runs, covering symbol resolution and any special treatment of the RISC-V global pointer symbol.
