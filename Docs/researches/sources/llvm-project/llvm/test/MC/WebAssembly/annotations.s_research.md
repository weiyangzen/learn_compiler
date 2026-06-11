# Research: sources/llvm-project/llvm/test/MC/WebAssembly/annotations.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/annotations.s`
Large positive annotation-printing test for wasm exception handling and block signatures: `try/catch/catch_all/rethrow/delegate/try_table`, block/loop type annotations, and branch label comments. Dependencies are wasm structured-control parser, EH feature flag, tag types, and pretty-printer annotation logic. Role is locking down human-readable assembly output, especially label-depth comments and typed block formatting. Risk: comments and label numbering are golden-text sensitive, but that is the point here.
