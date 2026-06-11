# Research: sources/llvm-project/llvm/test/MC/Mips/set-push-pop-directives.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/set-push-pop-directives.s`
Positive environment-stack test: `.set push` snapshots AT register choice, reorder state, ASE features (`msa`), and ISA selection, then `.set pop` restores them. Representative instructions (`lw`, `b`, `addvi.b`, `mod`, `lbux`) prove state restoration affects macro expansion, delay-slot insertion, and feature gating together.
