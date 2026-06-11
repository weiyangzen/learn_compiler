# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmax-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmax-diagnostics.s`
Negative test for `bfmax`. It validates restricted merge predicates, rejects `/z` forms and non-`.h` widths.

Integration role: parser validation for BF16 max. Risk: one diagnostic intentionally says “invalid operand” rather than “invalid element width,” so callers should not assume uniform wording across failures.
