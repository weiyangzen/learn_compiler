# Research: sources/sparse/validation/label-unused.c

## Purpose
`sources/sparse/validation/label-unused.c` is a Sparse validation fixture for label scoping, attributes, and statement-expression integration. The harness names the scenario `label-unused`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`, `bar`, `baz`.
- Attributes under test: `unused`.

## Control Flow
The exercised flow includes labels/gotos (labels: 1, `goto`: 0); explicit returns (3). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: label-unused
- Expected diagnostics block has 2 non-empty line(s); representative text: `label-unused.c:3:1: warning: unused label 'l'`.
