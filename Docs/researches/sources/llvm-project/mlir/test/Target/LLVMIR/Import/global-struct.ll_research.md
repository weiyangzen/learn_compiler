# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/global-struct.ll

## Purpose
This test checks import of a simple LLVM global using a named struct type.

## Important APIs/Data Structures
It defines a struct type and a global value initialized or typed with that struct. Expected MLIR uses `!llvm.struct<"...">` representation and an `llvm.mlir.global`.

## Control Flow
There is no executable control flow. The test focuses on type and global declaration import.

## Dependencies
It depends on `mlir-translate --import-llvm`, FileCheck, and LLVM dialect support for named struct types in globals.

## Integration Points
Struct global import is a basic path for frontend-generated aggregate storage. It interacts with type translation and global symbol creation.

## Risks
Named struct identity and body translation can regress, especially when empty or nested structs are involved in nearby tests.

## Test/Build Signals
FileCheck matching of the imported `llvm.mlir.global` type is the main signal.
