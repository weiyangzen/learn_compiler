# Research: sources/llvm-project/mlir/test/lib/IR/TestBytecodeRoundtrip.cpp

## Purpose
This file implements a bytecode roundtrip test pass covering custom bytecode reader/writer callbacks, dialect version downgrade/upgrade, custom type and attribute encodings, and unowned blob support.

## Important APIs/Data Structures
- `TestBytecodeRoundtripPass` is an `OperationPass<ModuleOp>` registered as `test-bytecode-roundtrip`.
- `TestDialectVersionParser` parses `major.minor` command-line values.
- Options are `test-dialect-version` and `test-kind`.
- The implementation uses `BytecodeWriterConfig`, `ParserConfig`, dialect version maps, type/attribute callbacks, `DialectBytecodeWriter`, `DialectBytecodeReader`, and `BytecodeDialectInterface`.

## Control Flow
`runOnOperation` dispatches to test kinds 0 through 7. The shared helper writes the current operation to an in-memory bytecode string, reparses it, and prints the new module. Individual tests override builtin or test dialect encodings for integer types and parameter attributes, force builtin-only encodings, exercise version downgrade checks for `TestVersionedOpA`, or write/read an unowned blob after a custom type encoding.

## Dependencies
The file depends on the local test dialect ops/types, MLIR bytecode reader and writer, parser support, operation support, pass options, command-line parsing, memory buffer utilities, and raw streams.

## Integration Points
The pass plugs into MLIR bytecode lit tests for callback, versioning, and compatibility behavior. It depends on `test::TestDialect` version objects and bytecode interfaces supplied by the test dialect.

## Risks
Callback behavior is highly version- and dialect-group-sensitive; a change in builtin encoding can invalidate assumptions in the tests. Several parse paths intentionally disable verification. `downgradeToVersion` asserts success in test 6, so incompatible IR can abort instead of producing a recoverable failure.

## Test/Build Signals
Useful signals are printed override messages, successful reprinted modules after roundtrip, expected downgrade diagnostics for incompatible versions, successful blob read messages, and bytecode parsing/writing failures surfacing as pass failures.
