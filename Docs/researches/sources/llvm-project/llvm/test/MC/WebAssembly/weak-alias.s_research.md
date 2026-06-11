# Research: sources/llvm-project/llvm/test/MC/WebAssembly/weak-alias.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/weak-alias.s`
Purpose: object test for weak aliases to both functions and data, including direct calls, indirect calls through stored table indices, and symbol-table/linking metadata. Important symbols are `foo`, weak alias `foo_alias`, `bar`, weak alias `bar_alias`, and pointer data `direct_address`/`alias_address`; the `REF` variant additionally checks table-number relocations under `+reference-types`. Risk: many section/symbol indices and relocation offsets are fixed. Study note: this shows Wasm models aliases as separate linking symbols that point at the same function/data segment, not as duplicated bodies.
