# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4a-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4a-diagnostics.s`
Negative parser/validator coverage for `umop4a` with `+sme-mop4,+sme-i16i64`, pinning exact diagnostics for invalid ZA tiles, restricted first-source range `z0..z14`, restricted second-source range `z16..z30`, vector-list shape, and suffix mismatches. Integration-wise this constrains AArch64 operand-class checking and error wording; study notes are the explicit lane/range rules in comments and `CHECK` strings.
