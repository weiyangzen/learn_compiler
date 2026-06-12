# Research: sources/sparse/validation/label-attr.c

## Purpose
`sources/sparse/validation/label-attr.c` is a Sparse validation fixture for label scoping, attributes, and statement-expression integration. The harness names the scenario `Label attribute`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`.
- Attributes under test: `unused`.

## Control Flow
The exercised flow includes labels/gotos (labels: 1, `goto`: 1); explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: Label attribute
