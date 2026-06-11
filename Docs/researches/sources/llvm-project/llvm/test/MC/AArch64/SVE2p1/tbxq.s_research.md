# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/tbxq.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/tbxq.s`
Purpose: positive encoding coverage for `tbxq` across all widths. Symbols/config: enabled by `+sme2p1` or `+sve2p1`; operands are `zdst.<t>, ztable.<t>, zindex.<t>`. Deps/integration: full MC encode/decode regression with unknown fallback checks. Risks/study: compare against `tblq.s` to see the difference between braced-table and plain-vector operand models.
