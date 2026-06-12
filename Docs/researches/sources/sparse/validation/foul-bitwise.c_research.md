# Research: sources/sparse/validation/foul-bitwise.c

## Purpose
`sources/sparse/validation/foul-bitwise.c` is a Sparse validation fixture for invalid or suspicious operator/type combinations. The harness names the scenario `foul bitwise`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Types/data structures: `__le16`.
- Functions or callable symbols: `foo`, `baz`, `barf`, `bar`.
- Attributes under test: `bitwise`.

## Control Flow
The exercised flow includes explicit returns (5). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: foul bitwise
- Expected diagnostics block has 6 non-empty line(s); representative text: `foul-bitwise.c:9:16: warning: restricted __le16 degrades to integer`.
