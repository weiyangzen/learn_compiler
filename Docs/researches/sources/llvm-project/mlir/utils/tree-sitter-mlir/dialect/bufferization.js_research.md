# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/dialect/bufferization.js

## Purpose
This module contributes bufferization dialect operation rules to the MLIR tree-sitter grammar.

## Important APIs/Data Structures
It exports `bufferization_dialect`, covering `bufferization.alloc_tensor`, `bufferization.to_buffer`, and `bufferization.to_tensor`. Named fields include `in`, `copy`, `size_hint`, `tensor`, `memref`, `restrict`, `writable`, `attributes`, and `return`.

## Control Flow
When selected as a custom operation, the rule matches one of the three operation forms, consuming operands, optional keywords, optional attributes, and type annotations.

## Dependencies
Depends on shared grammar helpers including `_value_use_list_parens`, `value_use`, `restrict_attr`, `writable_attr`, `attribute`, and `_type_annotation`.

## Integration Points
Required by `grammar.js` and included in the `custom_operation` choice.

## Risks
Coverage is intentionally small and may omit newer bufferization operations. Optional keyword fields can accept some incomplete forms if surrounding type/attribute rules are broad.

## Test/Build Signals
Tree-sitter `generate` validates grammar shape, while corpus tests with bufferization snippets should validate parse trees. No bufferization corpus file is listed in this work item.
