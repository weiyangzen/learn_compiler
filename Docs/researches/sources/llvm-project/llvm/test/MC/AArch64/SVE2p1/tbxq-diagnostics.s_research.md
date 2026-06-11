# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/tbxq-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/tbxq-diagnostics.s`
Purpose: negative validation for `tbxq`. Symbols/config: checks suffix mismatches; first error is intentionally loose (`error: invalid`), second is explicit `invalid element width`. Deps/integration: parser/type-check coverage for the table-extension variant. Risks/study: the vague first diagnostic means this test is more brittle to matcher-order changes.
