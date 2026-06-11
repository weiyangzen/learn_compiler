# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/AsmParser/WebAssemblyAsmParser.cpp

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/AsmParser/WebAssemblyAsmParser.cpp`
- Purpose: full WebAssembly target asm parser, translating textual `.s` into `MCInst`s while also managing wasm-specific directive semantics and structured-control parsing.
- Important symbols/configuration: `WebAssemblyOperand` models token/int/float/symbol/branch-list/catch-list/type-list operands; `WebAssemblyAsmParser` maintains a parser-state machine (`FileStart` ... `DataSection`) plus a nesting stack for `block/loop/if/try/...`; directive handlers implement `.globaltype`, `.tabletype`, `.functype`, `.local`, import/export directives, tag types, and data directives.
- Dependencies/integration: depends on `WebAssemblyAsmTypeCheck`, wasm MC asm info/streamer/types, generated asm matcher, and `MCSymbolWasm`; `matchAndEmitInstruction` runs matcher, patches default alignment and wasm64 opcodes, optionally type-checks, then emits.
- Risks/study notes: the parser is doing more than syntax, including binary-format ordering constraints and structured-control validation; instruction names with `/` need custom reconstruction; feature implications are normalized manually (`bulk-memory => bulk-memory-opt`, `reference-types => call-indirect-overlong`); `getMnemonic` later uses a linear search in generated tables.
