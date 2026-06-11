# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/AsmParser/WebAssemblyAsmTypeCheck.h

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/AsmParser/WebAssemblyAsmTypeCheck.h`
- Purpose: declares the wasm asm type-checker API and its internal state model.
- Important symbols/configuration: defines `StackType` as a `std::variant`, `BlockInfo` with signature/stack-start/loop flag, and public entry points `funcDecl`, `localDecl`, `setLastSig`, `endOfFunction`, `typeCheck`, and `clear`.
- Dependencies/integration: used only by the assembler parser in this subset.
- Risks/study notes: header exposes the checker’s conceptual model clearly; exact matching is documented as not fully block-level precise yet, which matches comments in the implementation.
