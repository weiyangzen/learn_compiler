# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMCInstLower.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMCInstLower.cpp`
- Purpose: lowers WebAssembly `MachineInstr` into `MCInst`, including symbol references, type indices, function signatures, and final stack-form opcode selection.
- Important symbols/config: `WasmKeepRegisters` debug/test flag; `GetGlobalAddressSymbol`, `lowerSymbolOperand`, `lowerTypeIndexOperand`, `lowerEncodedFunctionSignature`, `removeRegisterOperands`.
- Dependencies/integration: uses `WebAssemblyAsmPrinter`, `WebAssemblyMachineFunctionInfo`, signature helpers from `WebAssemblyMachineFunctionInfo.cpp`, Wasm symbol metadata (`MCSymbolWasm`), and target flags like `MO_GOT`, `MO_TLS_BASE_REL`, `MO_CATCH_BLOCK_SIG`.
- Behavior notes: computes function/global symbol types lazily, synthesizes temporary symbols for type indices, decodes encoded signatures from `APInt`, and rewrites register-form opcodes to `_S` stack-form opcodes unless tests request register retention.
- Risks/study notes: several fatal paths enforce Wasm object constraints, e.g. no offsets on GOT/function/global/tag/table indices. This file is a key ABI boundary: wrong signature or symbol typing here will corrupt emitted Wasm metadata rather than just assembly text.
