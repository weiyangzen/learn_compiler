# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/directive-arch_extension-negative.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/directive-arch_extension-negative.s`
Negative tests for incremental `.arch_extension` toggling. It proves that `nosme2`, `nosve-b16b16`, `nosme-b16b16`, and `nossve-aes` actually revoke instruction availability after prior enables, with slightly different expected error text for `aesdimc` (“sve or ssve-aes”). Risk is brittleness around exact feature-diagnostic phrasing, especially where multiple features can satisfy one instruction.
