# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uzpq1-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uzpq1-diagnostics.s`
Purpose: negative coverage for `uzpq1`, the first-half unzip/pack quad operation. Symbols/config: rejects mismatched element widths between the three vector operands. Deps/integration: simple type-check regression for this new data-movement opcode. Risks/study: minimal file; most value is ensuring width inference stays strict.
