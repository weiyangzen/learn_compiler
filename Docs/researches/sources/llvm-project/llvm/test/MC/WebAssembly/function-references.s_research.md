# Research: sources/llvm-project/llvm/test/MC/WebAssembly/function-references.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/function-references.s`
Purpose: encoding/fixup test for function-reference and call-ref instructions under `+reference-types,+tail-call,+gc`, plus a negative gate when `tail-call` is absent. Important symbols are `call_ref_void`, `call_ref_sig`, and `return_call_ref_void`; it checks `ref.cast`, `call_ref`, and `return_call_ref` encodings plus `@TYPEINDEX` fixups. Risk: the parser currently does not enforce all feature predicates, so the negative coverage is intentionally limited to tail-call. Study note: this file shows that typed function refs are encoded through type-index fixups, not function symbols.
