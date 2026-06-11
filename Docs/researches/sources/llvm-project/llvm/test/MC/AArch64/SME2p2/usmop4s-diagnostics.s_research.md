# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/usmop4s-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/usmop4s-diagnostics.s`
Negative test for `usmop4s` validation rules: ZA tile ranges, first and second source restrictions, valid 2-register lists, and suffix legality. The main risk area it guards is accidental divergence between `usmop4a` and `usmop4s` operand checking.
