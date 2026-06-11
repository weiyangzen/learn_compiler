# Research: sources/llvm-project/llvm/test/MC/WebAssembly/data-section.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/data-section.s`
Purpose: minimal regression for a relocatable data symbol referenced from code on both `wasm32` and `wasm64`. Key symbols are `test0`, `.L.str`, and `.Ltestlabel`; `obj2yaml` checks imported memory flags, `DATACOUNT`, code relocation kind `R_WASM_MEMORY_ADDR_SLEB`, data segment opcode (`I32_CONST` vs `I64_CONST`), and data symbol entries in the linking section. Risk: section/body bytes and relocation offsets are precise. Study note: this is the small canonical pattern for a single local data segment plus a code relocation.
