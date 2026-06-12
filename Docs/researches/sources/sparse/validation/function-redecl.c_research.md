# Research: sources/sparse/validation/function-redecl.c

## Purpose
`sources/sparse/validation/function-redecl.c` is a Sparse validation fixture for function redeclaration compatibility. The harness names the scenario `function-redecl`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Macros: `__user`, `NULL`.
- Functions or callable symbols: `ret_type`, `ret_const`, `arg_type`, `arg_const`, `arg_as`, `arg_mod`, `arg_more_arg`, `arg_less_arg`, `arg_vararg`.
- Attributes under test: `address_space(1`.

## Control Flow
The exercised flow includes explicit returns (3). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: function-redecl
- Expected diagnostics block has 40 non-empty line(s); representative text: `function-redecl.c:5:6: error: symbol 'ret_type' redeclared with different type (different base types):`.
