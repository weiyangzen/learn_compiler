# Research: sources/sparse/validation/integer-const-expr.c

## Purpose
`sources/sparse/validation/integer-const-expr.c` is a Sparse validation fixture for integer constant expression and promotion semantics. The harness names the scenario `integer-const-expr`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Macros: `ICE_P`, `CHX_P`, `CST_P`, `TEST`.
- Functions or callable symbols: `square`, `bignum`, `_Static_assert`, `TEST`, `squarec`, `malloc`.
- Objects/globals touched by the test: `fla`, `vla`, `x`, `v`.
- Attributes under test: `__const__`.
- Builtins: `__builtin_choose_expr`, `__builtin_constant_p`, `__builtin_types_compatible_p`.

## Control Flow
The exercised flow includes conditional branches (`if`: 1); explicit returns (5). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -Wno-vla $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: integer-const-expr
- `check-command`: sparse -Wno-vla $file
