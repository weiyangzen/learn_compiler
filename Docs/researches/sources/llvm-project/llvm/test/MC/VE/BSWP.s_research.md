# Research: sources/llvm-project/llvm/test/MC/VE/BSWP.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/BSWP.s`
Tests `bswp` with scalar or parenthesized source plus a trailing mode bit `0/1`. Integration role is pinning the final mode field separately from the source-form encoding. Risk is mostly alias drift in disassembly text.
