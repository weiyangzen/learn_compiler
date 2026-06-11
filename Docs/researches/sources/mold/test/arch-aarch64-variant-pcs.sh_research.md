# Research: sources/mold/test/arch-aarch64-variant-pcs.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-aarch64-variant-pcs.sh`
Checks AArch64 `variant_pcs` propagation. A shared object built from assembler must expose `[VARIANT_PCS]` in `.dynsym`, and an executable using it must gain an `AARCH64_VARIANT_PCS` dynamic tag. This covers symbol attribute preservation into ELF metadata.
