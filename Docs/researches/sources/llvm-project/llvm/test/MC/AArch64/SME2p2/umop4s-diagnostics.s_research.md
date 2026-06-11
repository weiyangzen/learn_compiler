# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4s-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/umop4s-diagnostics.s`
Negative test for `umop4s` operand validation, matching the `umop4a` diagnostic structure: bad ZA rows, bad first/second source ranges, wrong list windows, and wrong type suffixes. This is important because it validates that the signed mnemonic reuses the same operand restrictions and emits stable parser errors.
