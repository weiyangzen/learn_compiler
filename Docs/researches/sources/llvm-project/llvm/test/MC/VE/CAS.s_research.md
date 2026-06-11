# Research: sources/llvm-project/llvm/test/MC/VE/CAS.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/CAS.s`
Atomic compare-and-swap (`cas.l`, `cas.w`) encoding test with memory and immediate-selector forms. It depends on atomic instruction tables and immediate-field packing; role is ensuring correct opcode split by element width and immediate handling. Study note: like other atomic tests here, it is purely MC-layer, not concurrency semantics.
