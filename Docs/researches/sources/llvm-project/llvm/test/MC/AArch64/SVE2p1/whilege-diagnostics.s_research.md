# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilege-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilege-diagnostics.s`
Purpose: negative validation for `whilege` predicate-as-counter and predicate-pair forms. Symbols/config: rejects invalid `vlx1` pattern, missing pattern operand, missing `pn` suffix/range, and malformed predicate pairs. Deps/integration: parser regression for SVE2.1 `while*` family with both `pnN.<t>` and `{pN.<t>,pN+1.<t>}` results. Risks/study: demonstrates two distinct result forms sharing a mnemonic.
