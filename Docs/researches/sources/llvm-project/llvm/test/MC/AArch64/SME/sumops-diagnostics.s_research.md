# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/sumops-diagnostics.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/sumops-diagnostics.s`
Negative validation suite for `sumops`, mirroring `sumopa-diagnostics.s`. It verifies tile-range limits, `/m` predicate-only usage, restricted predicate register class, and element-width matching between destination and source Z registers. Because the expected diagnostics are mostly identical to `sumopa`, this file mainly protects mnemonic-to-validator wiring.
