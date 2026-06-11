# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/AsmParser/WebAssemblyAsmTypeCheck.cpp

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/AsmParser/WebAssemblyAsmTypeCheck.cpp`
- Purpose: stack-machine type checker for WebAssembly assembly parsing.
- Important symbols/configuration: maintains a value `Stack`, `BlockInfoStack`, `LocalTypes`, and `LastSig`; uses variant-based `StackType` (`wasm::ValType`, `Ref`, `Any`, `Polymorphic`) to model exact, reference, wildcard, and unreachable-stack states; `typeCheck` contains opcode-specific rules for locals/globals/tables/memory/control flow/calls/throws/select plus a fallback that derives stack effects from the register-form instruction descriptor.
- Dependencies/integration: invoked from the asm parser unless `MCNoTypeCheck` or inline asm disables it; uses wasm symbol metadata (`MCSymbolWasm`) and helper APIs like `WebAssembly::getRegisterOpcode`.
- Risks/study notes: correctness depends on symbol metadata from directives (`.functype`, `.globaltype`, `.tabletype`, `.tagtype`); control-flow checking is nontrivial, especially `try_table`, polymorphic stacks, and exact-match behavior at block/function ends.
