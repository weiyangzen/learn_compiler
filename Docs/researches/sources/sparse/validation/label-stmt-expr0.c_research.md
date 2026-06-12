# Research: sources/sparse/validation/label-stmt-expr0.c

## Purpose
`sources/sparse/validation/label-stmt-expr0.c` is a Sparse validation fixture for label scoping, attributes, and statement-expression integration. The harness names the scenario `label-stmt-expr0`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `aft`, `bef`, `lab`.

## Control Flow
The exercised flow includes labels/gotos (labels: 1, `goto`: 3). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -Wno-decl $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.

## Test/Build Signals
- `check-name`: label-stmt-expr0
- `check-command`: sparse -Wno-decl $file
- Expected diagnostics block has 6 non-empty line(s); representative text: `label-stmt-expr0.c:6:9: error: label 'l' used outside statement expression`.
