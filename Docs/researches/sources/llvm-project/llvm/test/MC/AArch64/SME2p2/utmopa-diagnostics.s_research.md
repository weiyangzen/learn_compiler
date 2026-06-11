# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/utmopa-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/utmopa-diagnostics.s`
Negative diagnostics for `utmopa` in both `.h` and `.b` source variants, checking invalid ZA rows, bad vector-list shape, invalid ZK register banks, lane bounds, suffix mismatches, and movprfx-unrelated operand legality. Integration role is parser/error-regression coverage for the non-`u s` tmop mnemonic family.
