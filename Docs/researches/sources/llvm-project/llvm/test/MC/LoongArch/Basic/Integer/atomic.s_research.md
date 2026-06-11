# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/atomic.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/atomic.s`
Comprehensive atomic instruction encoding test. Shared coverage is `ll.w`/`sc.w`; LA64-only coverage adds `amswap/amadd/amand/amor/amxor/ammax/ammin`, db variants, `amcas*`, `ll.d/sc.d`, `sc.q`, and `llacq/screl`; it integrates as a wide memory-ordering and atomic opcode suite. Risk is constraint-heavy semantics hidden from this file; study ordinary, `_db`, compare-and-swap, then LL/SC families.
