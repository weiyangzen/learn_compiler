# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/dialect/arith.js

## Purpose
This module contributes arithmetic dialect operation rules to the MLIR tree-sitter grammar.

## Important APIs/Data Structures
It exports `arith_dialect`, a `choice` rule covering constants, integer and floating binary ops, extended arithmetic, comparisons, casts, negation, and select. Fields include `lhs`, `rhs`, `predicate`, `fastmath`, `in`, `cond`, `trueblk`, `falseblk`, and `return`.

## Control Flow
The parent grammar dispatches custom operations to `$.arith_dialect`. Each sequence consumes the op mnemonic, operands, optional attributes/fastmath flags, and return type annotation.

## Dependencies
Depends on common rules such as `value_use`, `_literal_and_type`, `attribute`, `fastmath_attr`, `string_literal`, `type`, and `_type_annotation`.

## Integration Points
Required and merged by `grammar.js`, allowing `arith.*` custom operations inside the global `operation` rule.

## Risks
The cast group uses only `_type_annotation`, while comments describe `: type($in) to type($out)`; parsing may be less strict or incomplete for some current MLIR forms. Predicate alternatives are hardcoded and need updates as dialect syntax evolves.

## Test/Build Signals
Tree-sitter generation and corpus tests are the main signals. Additional arithmetic-specific corpus cases would catch parse drift for casts, fastmath, and predicate forms.
