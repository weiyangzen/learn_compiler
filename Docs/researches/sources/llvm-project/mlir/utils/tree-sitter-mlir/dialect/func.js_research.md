# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/dialect/func.js

## Purpose
This module contributes function dialect operation rules to the MLIR tree-sitter grammar.

## Important APIs/Data Structures
It exports `func_dialect`, covering `func.func`, `func.return`, `return`, `func.call`, `call`, `func.call_indirect`, `call_indirect`, `func.constant`, and `constant`. It reuses `_op_func` for function definitions.

## Control Flow
The parent grammar chooses this dialect for function-related custom operations. Calls match callee/operands/result type forms, returns match optional result lists, and function definitions parse name, argument list, optional return, attributes, and body.

## Dependencies
Depends on shared rules such as `_op_func`, `_value_use_type_list`, `symbol_ref_id`, `_value_use_list_parens`, `_function_type_annotation`, `attribute`, and `_type_annotation`.

## Integration Points
Required by `grammar.js`. Function parsing is central because many corpus snippets nest other dialect operations inside `func.func` regions.

## Risks
Generic aliases like bare `call`, `return`, and `constant` can overlap with other dialect syntaxes. Function attribute parsing is delegated to common rules and may not cover all current MLIR function attribute forms.

## Test/Build Signals
Tree-sitter corpus snippets with functions, calls, and returns validate this module. `tree-sitter test` should confirm stable parse trees.
