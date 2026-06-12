# Research: sources/llvm-project/mlir/include/mlir/Target/Wasm/WasmBinaryEncoding.h

## Purpose
Defines WebAssembly binary-format byte constants used by the Wasm importer/emitter code.

## Important APIs/Data Structures
`WasmBinaryEncoding` contains nested structs for `OpCode`, `Type`, `Import`, `LimitHeader`, `GlobalMutability`, and `Export`, plus `endByte`. Constants are `std::byte` values for control, local/global, numeric, conversion, type, import/export, and limit encodings.

## Control Flow
There is no runtime control flow; consumers reference constants while parsing or writing Wasm byte streams. The structure groups constants by binary-format section or instruction category.

## Dependencies
Depends only on `<cstddef>` for `std::byte`. Semantics depend on the WebAssembly binary format specification.

## Integration Points
Integrated by `WasmImporter` implementation and any Wasm target code needing stable opcode/type byte names instead of magic literals.

## Risks
Spec drift or missing opcodes can limit importer coverage. Misnamed constants or wrong byte values cause silent parse/emission errors.

## Test/Build Signals
Signals include Wasm binary import tests, opcode decoding tests, and comparison against known Wasm binaries.
