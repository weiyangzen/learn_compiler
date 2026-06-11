# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9-sysp-diagnostics.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9-sysp-diagnostics.s`
Diagnostics for generic `sysp` paired-register syntax and for `tlbip` operand forms such as `RVAE3IS`, `VAE3`, and `IPAS2E1`. It validates low-level parser rules around pair registers, `xzr` pairing, commas, and whether a given TLBI op expects no register, one register, or a register pair.
