# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilehs-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilehs-diagnostics.s`
Negative diagnostic coverage for `whilehs`. It checks illegal scalar operand combinations and missing predicate element suffixes.

Integration/study note: this is one of a repeated family of narrow parser tests; value comes from ensuring each mnemonic is wired to the same operand validator and produces the expected error path.
