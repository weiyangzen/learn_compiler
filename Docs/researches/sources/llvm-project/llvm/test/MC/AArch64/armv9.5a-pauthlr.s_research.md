# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-pauthlr.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-pauthlr.s`
Comprehensive FEAT_PAUTH_LR suite covering PAC/AUT instructions, PC-relative label/immediate forms with `fixup_aarch64_pcrel_branch16`, register forms (`autiasppcr`, `retaasppcr`), special `171615` mnemonics, and the `pacm` hint alias. Dependencies are `llvm-mc`, `llvm-objdump`, feature gating, and disassembly address rendering; the biggest risk is keeping assembler fixups, printer aliases, and unsupported-feature fallback aligned.
