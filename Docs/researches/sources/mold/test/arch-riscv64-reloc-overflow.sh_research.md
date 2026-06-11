# Research: sources/mold/test/arch-riscv64-reloc-overflow.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-riscv64-reloc-overflow.sh`
Negative test for out-of-range RISC-V call relocation when sections are spaced too far apart. One placement must succeed, the slightly farther one must fail with `R_RISCV_CALL_PLT ... out of range`. This protects overflow diagnostics and distance math.
