# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/dialect/builtin.js

## Purpose
This module contributes builtin MLIR operation rules to the tree-sitter grammar.

## Important APIs/Data Structures
It exports `builtin_dialect`, a right-precedenced choice for `builtin.module`/`module` and `builtin.unrealized_conversion_cast`/`unrealized_conversion_cast`. Fields include `name`, `attributes`, `body`, `inputs`, and `outputs`.

## Control Flow
The parent custom-operation rule dispatches to this module for builtin ops. Module parsing consumes an optional bare name, optional attributes, and a region body; conversion-cast parsing consumes optional typed inputs and output types.

## Dependencies
Depends on common grammar rules `bare_id`, `attribute`, `region`, `_value_use_type_list`, and `_type_list_no_parens`.

## Integration Points
Required by `grammar.js` and included as the first dialect-specific alternative in `custom_operation`.

## Risks
Only two builtin operation families are covered. Attribute syntax for module uses the generic optional `attribute` rule, which may not exactly match all attr-dict-with-keyword forms.

## Test/Build Signals
Tree-sitter corpus tests that include top-level `module` regions and unrealized conversion casts validate this module's behavior.
