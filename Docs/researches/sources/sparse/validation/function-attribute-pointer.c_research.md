# Research: sources/sparse/validation/function-attribute-pointer.c

## Purpose
`sources/sparse/validation/function-attribute-pointer.c` is a Sparse validation fixture for function attribute parsing, propagation, and redeclaration checks. The harness names the scenario `function-attribute-pointer`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Macros: `__noreturn`.
- Functions or callable symbols: `set_die`, `set_die_nr`, `die`, `die_nr`, `foo`.
- Attributes under test: `__noreturn__`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: function-attribute-pointer
- Expected diagnostics block has 6 non-empty line(s); representative text: `function-attribute-pointer.c:14:20: warning: incorrect type in argument 1 (different modifiers)`.
