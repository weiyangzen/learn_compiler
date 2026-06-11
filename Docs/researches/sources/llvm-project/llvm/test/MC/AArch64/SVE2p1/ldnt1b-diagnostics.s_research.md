# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1b-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1b-diagnostics.s`
Negative test for non-temporal structured byte loads `ldnt1b`. It matches `ld1b-diagnostics.s`: vector-list validity, PN counter restriction, `/z` predication, and list-width-based `mul vl` immediate constraints.

Integration role: parser validation for non-temporal load variants. Study note: only the mnemonic/opcode changes from `ld1b`; operand grammar is intentionally reused.
