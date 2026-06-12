# Research: sources/sparse/validation/init-wstring.c

## Purpose
`sources/sparse/validation/init-wstring.c` is a Sparse validation fixture for initializer parsing and object layout. The harness names the scenario `init-wstring`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Types/data structures: `struct s`.
- Functions or callable symbols: `_Static_assert`.

## Control Flow
The exercised flow includes loops (`for`: 3, `while`: 0, `do`: 0). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -Winit-cstring $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.

## Test/Build Signals
- `check-name`: init-wstring
- `check-command`: sparse -Winit-cstring $file
- Expected diagnostics block has 2 non-empty line(s); representative text: `init-wstring.c:29:38: warning: too long initializer-string for array of char(no space for nul char)`.
