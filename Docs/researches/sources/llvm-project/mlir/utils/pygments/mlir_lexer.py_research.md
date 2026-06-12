# Research: sources/llvm-project/mlir/utils/pygments/mlir_lexer.py

## Purpose
This file defines a Pygments lexer for MLIR source highlighting.

## Important APIs/Data Structures
`MlirLexer` subclasses `RegexLexer`, declares aliases and filename patterns, and defines token states `root`, `string`, and `angled-type`. The nested `VariableList` lexer tokenizes comma-separated SSA result lists.

## Control Flow
Pygments drives regex matching from `root`. Rules recognize comments, operation names with or without result assignment, attribute/type alias definitions, SSA values, symbol references, block labels, builtin and container types, affine constructs, literals, strings, punctuation, and operators. The lexer pushes into `string` for quoted strings and recursively into `angled-type` for nested type parameters.

## Dependencies
Depends on Pygments lexer/token APIs and Python `re`.

## Integration Points
Can be registered or imported by documentation tooling, editors, or syntax highlighters needing MLIR tokenization.

## Risks
Regex tokenization is approximate and can diverge from the MLIR parser. The operation-with-assignment pattern has a deliberately broad result-list rule that may mis-highlight malformed text. Builtin type lists must be kept synchronized between root and angled states.

## Test/Build Signals
Lexer tests should feed representative MLIR with operations, aliases, strings, nested types, affine maps, comments, and numeric forms. Visual diffs in generated docs are useful integration signals.
