# Research: sources/llvm-project/llvm/test/MC/VE/MUL.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/MUL.s`
Integer multiply family coverage: `mulu.l/w`, `muls.w.sx/zx`, `muls.l`, `muls.l.w`. Dependencies are arithmetic encoder tables and signedness suffix parsing. Role is one of the denser scalar arithmetic mapping tests. Study note: `.l.w` is a separate mnemonic family, not just a formatting variant.
