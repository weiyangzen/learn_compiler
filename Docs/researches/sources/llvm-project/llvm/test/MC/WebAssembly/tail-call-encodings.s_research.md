# Research: sources/llvm-project/llvm/test/MC/WebAssembly/tail-call-encodings.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/tail-call-encodings.s`
Purpose: encoding/fixup test for tail-call instructions, with and without reference-types. Important symbols are `bar1`, `foo1`, and `foo2`; checks cover `return_call` symbol fixups and `return_call_indirect` type-index fixups, plus a reference-types-specific printed table name for indirect form. Risk: the same opcode is checked through two printing modes, so printer defaults matter. Study note: this is the minimal Wasm tail-call byte-level reference in the set.
