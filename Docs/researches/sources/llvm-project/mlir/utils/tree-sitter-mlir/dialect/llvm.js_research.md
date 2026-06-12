# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/dialect/llvm.js

## Purpose
This module contributes minimal LLVM dialect operation rules to the MLIR tree-sitter grammar.

## Important APIs/Data Structures
It exports `llvm_dialect`, covering `llvm.func` via the shared `_op_func` rule and `llvm.return` with optional result operands.

## Control Flow
Custom operation parsing dispatches to this dialect for LLVM function definitions or returns. Return parsing consumes optional attributes and optional typed results.

## Dependencies
Depends on common grammar rules `_op_func`, `attribute`, and `_value_use_type_list`.

## Integration Points
Required by `grammar.js` and included in the `custom_operation` choice.

## Risks
Coverage is very limited for the LLVM dialect; most `llvm.*` operations are not represented here and will fail custom parsing unless accepted as generic operations elsewhere.

## Test/Build Signals
Tree-sitter tests with `llvm.func` and `llvm.return` are sufficient for current coverage, but broader LLVM dialect parsing would require many more corpus cases.
