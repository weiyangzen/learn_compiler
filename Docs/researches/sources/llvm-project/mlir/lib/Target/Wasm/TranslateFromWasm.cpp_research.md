# Research: sources/llvm-project/mlir/lib/Target/Wasm/TranslateFromWasm.cpp

## Purpose
This file implements the WebAssembly binary importer. It parses a Wasm module from an LLVM `SourceMgr` buffer and constructs an MLIR `ModuleOp` containing WasmSSA dialect operations.

## Important APIs/data structures
Important internal structures include `WasmSectionType`, `WasmModuleSymbolTables`, `ValueStack`, `ExpressionParser`, `ParserHead`, and `WasmBinaryParser`. `ParserHead` provides byte, LEB128, name, limit, type, table, import, and block-type parsing. `ExpressionParser` maps Wasm stack-machine opcodes to WasmSSA operations while tracking locals and label nesting. The public entry point is `mlir::wasm::importWebAssemblyToModule`.

## Control Flow
`WasmBinaryParser` validates the magic header and version, registers sections with `SectionRegistry`, creates a module, and parses sections in dependency order: types, imports, functions, tables, memories, globals, code, and exports. Section item specializations build imports, funcs, globals, memories, tables, and export renames. Function bodies are parsed by `parseCodeFor`, which declares locals, parses expressions, and replaces a placeholder return. Expression parsing consumes opcodes, dispatches through template specializations, pops operands from `ValueStack`, creates WasmSSA ops, and pushes results.

## Dependencies
The file depends on WasmSSA dialect definitions, Wasm binary encoding constants, the Wasm importer interface, MLIR builders and attributes, LLVM endian and LEB128 helpers, diagnostics, and debug logging.

## Integration Points
`TranslateRegistration.cpp` calls `importWebAssemblyToModule` for the `import-wasm` translation. The generated IR integrates with WasmSSA symbol tables through `FlatSymbolRefAttr`, `SymbolTable`, import ops, and export renaming.

## Risks
The importer supports a bounded opcode and section subset; unsupported opcodes become diagnostics. Stack typing, local/global index validation, section uniqueness, and export index checks are critical. Diagnostics mark parser validity through a context handler. There are assertions around function body shape and symbol lookup that assume earlier construction succeeded.

## Test/build signals
Build signal is compilation of `MLIRTargetWasmImport`. Behavioral tests should cover valid header/version parsing, malformed sections, imports/exports, local/global access, numeric operations, block/loop/if control flow, and code-section body parsing.
