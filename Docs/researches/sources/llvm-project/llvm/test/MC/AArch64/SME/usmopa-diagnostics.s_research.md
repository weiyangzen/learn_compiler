# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/usmopa-diagnostics.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/usmopa-diagnostics.s`
Negative validation suite for `usmopa`. It checks destination tile bounds, restricted `/m` predicates, and required source widths, all with line-exact `FileCheck` diagnostics. Compared with `umopa`, all bad-width cases here normalize to `invalid element width`, so this file also documents subtle diagnostic-path differences inside similar instruction families.
