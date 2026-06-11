# Research: sources/mold/test/arch-riscv64-variant-cc.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-riscv64-variant-cc.sh`
Checks propagation of RISC-V `variant_cc`. Shared object dynsym must mark `foo` with `[VARIANT_CC]`, and the executable using it must get `RISCV_VARIANT_CC` in the dynamic section. This is ELF attribute metadata coverage.
