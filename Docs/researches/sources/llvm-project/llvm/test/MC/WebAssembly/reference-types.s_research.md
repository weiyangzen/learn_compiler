# Research: sources/llvm-project/llvm/test/MC/WebAssembly/reference-types.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/reference-types.s`
Purpose: printer/encoding coverage for basic reference-type instructions under `+reference-types,+gc`. Important symbols are the small functions `ref_is_null`, `ref_null_test`, `ref_test_test`, signature-carrying ref functions, `ref_select_test`, `ref_block_test`, and `ref_func_test`; coverage includes `ref.null_*`, `ref.is_null`, `ref.test`, typed signatures with `funcref`/`externref`/`exnref`, typed select shorthands, reference-typed blocks, and `ref.func` fixups. Risk: encoded bytes and fixup placeholders are exact. Study note: this file is the compact map of reference-type syntax accepted by the assembler.
