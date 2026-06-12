# Research: sources/sparse/validation/label-positioning.c

## Purpose
`sources/sparse/validation/label-positioning.c` is a Sparse validation fixture for label scoping, attributes, and statement-expression integration. The harness names the scenario `label-positioning`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `someval`, `func`.

## Control Flow
The exercised flow includes conditional branches (`if`: 1); switch dispatch (`switch`: 3, `case`: 5); labels/gotos (labels: 1, `goto`: 1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.

## Test/Build Signals
- `check-name`: label-positioning
- Expected diagnostics block has 4 non-empty line(s); representative text: `label-positioning.c:7:30: warning: statement expected after case label`.
