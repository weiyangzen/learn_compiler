# Research: sources/llvm-project/llvm/test/MC/Mips/sort-relocation-table.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/sort-relocation-table.s`
Specification-heavy test for MIPS relocation-table sorting rules, especially pairing/ordering of `R_MIPS_HI16` with `R_MIPS_LO16` and `R_MIPS_GOT16` with `R_MIPS_LO16` on local symbols. Each synthetic section encodes one matching-orphaning scenario; integration role is in `MipsELFObjectWriter` relocation post-processing, with high risk because incorrect order can silently mislink.
