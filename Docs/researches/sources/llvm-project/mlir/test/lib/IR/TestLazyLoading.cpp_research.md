# Research: sources/llvm-project/mlir/test/lib/IR/TestLazyLoading.cpp

## Purpose
This file tests MLIR bytecode lazy loading by serializing the current operation, reading it with lazy materialization enabled, and recursively materializing queued operations.

## Important APIs/Data Structures
- `LazyLoadingPass` is a generic `OperationPass<>` registered as `test-lazy-loading`.
- Option `bytecode-version` controls desired bytecode version.
- It uses `BytecodeWriterConfig`, `BytecodeReader`, `ParserConfig`, `MemoryBufferRef`, `Block`, and `BytecodeReader::materialize`.

## Control Flow
The pass writes the current operation to bytecode, wraps it in a memory buffer, constructs a lazy `BytecodeReader`, reads top-level operations into a temporary block, and tracks operations pending materialization. It prints each operation before and after materialization until the queue is empty.

## Dependencies
The file depends on the local test dialect, bytecode reader/writer, builtin IR, operation support, pass infrastructure, memory buffers, and raw streams.

## Integration Points
`registerLazyLoadingTestPasses()` registers the pass for bytecode lazy-loading lit tests.

## Risks
Verification is disabled after parse to allow partially materialized operations. The temporary block owns parsed operations during the test; materialization failures must be caught immediately to avoid misleading printed IR.

## Test/Build Signals
Expected output includes counts of operations to materialize, before/after materialization dumps, and pass failures on bytecode write/read/materialize errors.
