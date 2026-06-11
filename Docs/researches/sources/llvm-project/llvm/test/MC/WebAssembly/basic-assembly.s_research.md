# Research: sources/llvm-project/llvm/test/MC/WebAssembly/basic-assembly.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/basic-assembly.s`
Purpose: broad WebAssembly MC smoke test that round-trips textual assembly and separately verifies object emission under `+tail-call,+reference-types,+atomics,+simd128,+nontrapping-fptoint`. Key symbols are `something1/2/3`, `__stack_pointer`, `__cpp_exception`, `.L.str`, and the empty `externref`/`funcref`/`exnref` tables; it exercises function/global/tag/table directives, locals, immediates, control flow, indirect/tail calls, SIMD, atomics, relocatable data references, data/init-array sections, and printer normalization via `llvm-mc` + `FileCheck`. Risk: golden text is intentionally wide and brittle to printer spelling/default-table-name changes. Study note: this is the best single specimen here for mapping Wasm pseudo-ops to printed assembly and section layout.
