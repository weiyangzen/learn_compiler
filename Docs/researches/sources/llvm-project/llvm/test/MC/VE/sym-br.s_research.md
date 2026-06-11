# Research: sources/llvm-project/llvm/test/MC/VE/sym-br.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/sym-br.s`
Symbolic branch relocation test for `b.l.t` and `br.l.t` with plain symbol, symbol+offset, and base-register forms. Dependencies are relocation selection (`R_VE_REFLONG` vs `R_VE_SREL32`) and symbolic expression parsing. Role is validating control-flow relocation emission. Risk is low but relocation offsets are layout-sensitive.
