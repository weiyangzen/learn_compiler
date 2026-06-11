# Research: sources/llvm-project/llvm/test/MC/VE/CMOV.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/CMOV.s`
Covers VE conditional moves across scalar widths and many condition suffixes: `at/af`, ordered compares, NaN-aware compares, and source forms using regs, immediates, and parenthesized immediates. Role is protecting an especially wide alias surface. Risk/study note: disassembly canonicalizes bare `cmov.l` to `cmov.l.at`, so the file also captures canonical pretty-printing.
