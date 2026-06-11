# Research: sources/llvm-project/llvm/test/MC/WebAssembly/alias.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/alias.s`
Simpler wasm alias test where `.set sym_b, sym_a` should create an exact data-symbol alias with the same address and size. Role is baseline symbol-alias emission coverage. Risk is low.
