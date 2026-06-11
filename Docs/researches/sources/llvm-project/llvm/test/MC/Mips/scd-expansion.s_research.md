# Research: sources/llvm-project/llvm/test/MC/Mips/scd-expansion.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/scd-expansion.s`
Same idea as `sc-expansion.s`, but for 64-bit `scd` on MIPS64 and MIPS64R6 only. It focuses on large signed and unsigned offsets, symbol-address materialization, and PIC GOT-displacement cases; the primary integration role is protecting the address-lowering path for 64-bit atomic store-conditional pseudos.
