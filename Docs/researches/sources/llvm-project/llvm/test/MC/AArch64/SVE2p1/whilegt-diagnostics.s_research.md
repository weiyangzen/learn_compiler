# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilegt-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilegt-diagnostics.s`
Purpose: negative validation for `whilegt`. Symbols/config: same invalid pattern, missing operand, bad `pn` suffix/range, and malformed predicate-pair checks as `whilege-diagnostics.s`. Deps/integration: keeps diagnostics aligned across relational variants. Risks/study: changes in shared `while*` parsing will usually need synchronized updates here too.
