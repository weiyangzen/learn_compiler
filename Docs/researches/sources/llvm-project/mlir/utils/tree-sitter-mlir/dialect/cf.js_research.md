# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/dialect/cf.js

## Purpose
This module contributes control-flow dialect operation rules to the MLIR tree-sitter grammar.

## Important APIs/Data Structures
It exports `cf_dialect`, covering `cf.assert`, `cf.br`, `cf.cond_br`, and `cf.switch`, plus `cf_case_label` for `case` and `default` labels.

## Control Flow
The grammar matches control-flow mnemonics, block successors, conditions, messages, switch flag/type, and case-successor lists. Optional attributes are consumed at operation ends.

## Dependencies
Depends on shared rules `value_use`, `string_literal`, `successor`, `_value_use_and_type`, `integer_literal`, and `attribute`.

## Integration Points
Required by `grammar.js` and exposed through the global `custom_operation` choice.

## Risks
The `cf.switch` grammar is compact relative to the comment and may not encode all operand/type forms from MLIR's custom printer. Case-list parsing requires at least one case entry.

## Test/Build Signals
Tree-sitter generation catches grammar conflicts; control-flow corpus samples should exercise branches and switch forms.
