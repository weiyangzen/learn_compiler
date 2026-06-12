# Research: sources/sparse/validation/label-scope-cgoto.c

## Purpose
`sources/sparse/validation/label-scope-cgoto.c` is a Sparse validation fixture for label scoping, attributes, and statement-expression integration. The harness names the scenario `label-scope-cgoto`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`, `bar`, `baz`, `qux`, `quz`, `qxu`, `qzu`.
- Objects/globals touched by the test: `p`.

## Control Flow
The exercised flow includes labels/gotos (labels: 1, `goto`: 7). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -Wno-decl $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.

## Test/Build Signals
- `check-name`: label-scope-cgoto
- `check-command`: sparse -Wno-decl $file
- Expected diagnostics block has 11 non-empty line(s); representative text: `label-scope-cgoto.c:12:19: error: label 'l' used outside statement expression`.
