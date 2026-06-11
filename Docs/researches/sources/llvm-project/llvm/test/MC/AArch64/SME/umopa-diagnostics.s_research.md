# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/umopa-diagnostics.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/umopa-diagnostics.s`
Negative validator for `umopa`. It checks tile-range limits, restricted `/m` predicates, and source-width compatibility; compared with `sumopa-diagnostics.s`, one notable detail is the first bad-width case expects generic `invalid operand for instruction` instead of `invalid element width`, so exact diagnostic wording differs by mnemonic/parser path. Risk is brittle dependence on those wording differences.
