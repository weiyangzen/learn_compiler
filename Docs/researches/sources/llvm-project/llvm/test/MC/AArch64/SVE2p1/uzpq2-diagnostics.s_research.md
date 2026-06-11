# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uzpq2-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uzpq2-diagnostics.s`
Purpose: negative coverage for `uzpq2`. Symbols/config: same width-mismatch checks as `uzpq1-diagnostics.s`. Deps/integration: parser/type-check regression for the second-half unzip variant. Risks/study: should stay mechanically identical to `uzpq1-diagnostics.s` except mnemonic.
