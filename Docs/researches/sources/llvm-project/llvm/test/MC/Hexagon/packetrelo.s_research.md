# Research: sources/llvm-project/llvm/test/MC/Hexagon/packetrelo.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/packetrelo.s`
Checks relocations emitted from a packet containing both `call ##foo` and `memw(##a) = r0`. Important artifacts are paired X-relocations like `R_HEX_B32_PCREL_X`/`R_HEX_B22_PCREL_X` and `R_HEX_32_6_X`/`R_HEX_16_X`, validated via `llvm-objdump -r -d`; it integrates at the ELF relocation writer boundary. Risk is high brittleness to relocation-print format; study as packetized extended-immediate relocation behavior.
