# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilehs-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilehs-diagnostics.s`
Purpose: negative validation for unsigned `whilehs`. Symbols/config: same invalid-pattern, missing-operand, bad-`pn`, and malformed-pair checks as sibling files. Deps/integration: shared parser regression for the `while*` family. Risks/study: good guard against accidental drift between signed and unsigned mnemonic handling.
