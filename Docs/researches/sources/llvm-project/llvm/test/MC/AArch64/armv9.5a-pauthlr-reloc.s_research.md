# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-pauthlr-reloc.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-pauthlr-reloc.s`
Object-generation negative test proving relocations are not supported for label-based PAC/AUT instructions like `autiasppc undef_label` and `autibsppc undef_label`. This is important ABI/tooling behavior: assembly syntax may parse, but relocation emission is intentionally blocked.
