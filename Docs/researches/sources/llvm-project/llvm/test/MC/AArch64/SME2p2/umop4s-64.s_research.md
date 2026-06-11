# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4s-64.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4s-64.s`
Positive `.d` destination coverage for `umop4s`, gated by `+sme-mop4,+sme-i16i64`, with round-trip checks identical to the `umop4a` 64-bit test. It documents the 64-bit signed form’s opcode lane and preserves exact feature-error text for missing `sme-i16i64` or `sme-mop4`.
