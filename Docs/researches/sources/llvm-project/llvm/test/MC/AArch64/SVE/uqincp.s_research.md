# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincp.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincp.s`
Positive encode/decode test for `uqincp` on scalar and vector destinations, including predicate suffix inference and wide-register edge cases like `wzr`/`p15`. Integration-wise it checks parser canonicalization, encoding, feature gating, and objdump output formatting.
