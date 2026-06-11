# Research: sources/llvm-project/llvm/test/MC/PowerPC/deprecated-p7.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/deprecated-p7.s`
Verifies `mftb` prints as canonical `mfspr 3, 268` on newer Power targets without a deprecation warning, while older `601` still accepts `mftb` directly. It documents mnemonic canonicalization differences by CPU generation.
