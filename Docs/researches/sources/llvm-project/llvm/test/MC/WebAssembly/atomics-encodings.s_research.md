# Research: sources/llvm-project/llvm/test/MC/WebAssembly/atomics-encodings.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/atomics-encodings.s`
Broad positive encoding suite for wasm atomics without type checking, covering notify/wait, `atomic.fence`, atomic loads/stores, all RMW ops, and cmpxchg across widths. Dependencies are atomic feature-gated opcode tables and immediate alignment/offset encoding. Role is foundational encoding coverage for the atomic opcode space. Study note: this file is essentially the opcode map for the `0xfe` prefixed atomics extension.
