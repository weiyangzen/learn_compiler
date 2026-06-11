# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/umops-diagnostics.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/umops-diagnostics.s`
Negative diagnostics file for `umops`, parallel to `umopa-diagnostics.s`. It validates tile ranges, predicates, `/m`-only qualifiers, and bad source element widths, again with a mixture of generic and specific diagnostic text. Its integration value is mostly regression protection against mnemonic-specific validator regressions.
