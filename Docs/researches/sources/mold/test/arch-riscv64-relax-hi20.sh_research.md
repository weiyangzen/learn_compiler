# Research: sources/mold/test/arch-riscv64-relax-hi20.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-riscv64-relax-hi20.sh`
RISC-V `%hi/%lo` relaxation and symbol-size preservation test. Relaxed output should shrink some symbol materializations, changing function symbol sizes in `readelf --syms` while preserving returned values. This directly reflects `shrink-sections.cc` symbol-value updates.
