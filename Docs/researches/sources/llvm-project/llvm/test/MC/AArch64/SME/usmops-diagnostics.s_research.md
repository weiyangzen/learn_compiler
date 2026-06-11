# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/usmops-diagnostics.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/usmops-diagnostics.s`
Negative diagnostics for `usmops`. It covers tile-range violations, invalid restricted predicates, bad `/z` qualifiers, and invalid source element widths; expected diagnostics match the `usmopa` style more closely than the `umopa/umops` style. Risk is high duplication, but that duplication is intentional to pin per-mnemonic behavior.
