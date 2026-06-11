# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/srshlr-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/srshlr-diagnostics.s`
Negative coverage for `srshlr`, with the familiar destructive-register and restricted-predicate checks. Its role is to keep the “right” opcode variant from reusing the wrong parser tables.
